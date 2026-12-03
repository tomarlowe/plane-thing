# Testing

This page says what has been tested, how, and what has not. Plane Thing was written with an AI assistant (see
[how this was built](how-this-was-built.md)), so the honest answer to "does it work?" matters more than usual.

**The short version:** the logic is covered by 165 automated tests, and the whole app runs in a simulator. All of that uses
made-up data. Nothing in the automated testing has talked to a live flight service, run on a real Car Thing, or exported a
file from a real phone. That is what the [device test checklist](device-test-checklist.md) is for. Its owner has since driven
with version 0.1.0 for about a day and checked the 0.2.0 features by hand (see
[real-device results so far](#real-device-results-so-far)), but he has not gone through the checklist item by item.

## What runs automatically

Every push and pull request runs these in GitHub Actions (`.github/workflows/ci.yml`):

| Step                                      | What it checks                                                                              |
| ----------------------------------------- | ------------------------------------------------------------------------------------------- |
| `bun install --frozen-lockfile`           | The lockfile matches `package.json`                                                         |
| `bun run --cwd apps/plane-thing typecheck` | Strict TypeScript over the app, the settings page and the tests                            |
| `bun run --cwd apps/plane-thing test`      | The 165 unit tests below                                                                   |
| `bun run check`                           | Build, bundle, catalog generation and validation, and a version bump on any changed app    |

You can run the same things on your own computer. From the repository root:

```sh
bun install
bun run --cwd apps/plane-thing typecheck
bun run --cwd apps/plane-thing test
bun run check
```

## The unit tests

The tests live in `apps/plane-thing/src/tests/`. They cover the logic that has no screen code in it.

| File                    | Tests | What it covers                                                                                                  |
| ----------------------- | ----: | --------------------------------------------------------------------------------------------------------------- |
| `adsb.test.ts`          |    11 | Reading the flight services' replies, distance and bearing, ground vehicles, owner names, building request URLs |
| `airports.test.ts`      |    13 | Unpacking the real airport file, auto/country/world scoping, nearest airport, commercial-only for Arrivals       |
| `emergency-watch.test.ts` |  12 | The two-sightings rule, alert once, false-alarm cases, the watch list matching, the jump-to-Radar range         |
| `geo-units.test.ts`     |    13 | Distances, bearings, unit conversion, clock text in a time zone                                                  |
| `log-export.test.ts`    |    31 | One row per aircraft, saving in pieces, clearing, CSV columns and quoting, KML, marking Visually Verified, the lists on the Log & Photos screen |
| `manifest.test.ts`      |     6 | Every setting is declared, defaults are consistent, every choice has a label                                     |
| `parsers.test.ts`       |    17 | FAA status, routes, the three photo services, sister-aircraft selection, arrival estimates                       |
| `look.test.ts`          |    16 | The look-here arithmetic: which heading to trust, clock position, how high to look, the wording                  |
| `repo.test.ts`          |    33 | The whole data layer against a simulated platform: feeds, fallbacks, errors, saving and reloading the log, which plane the Overhead screen is about, marking a plane Visually Verified and keeping its photo |
| `savedphoto.test.ts`    |     6 | Saving a picture as text and reading it back, too-big pictures, damaged or foreign saved data                    |
| `titlelabel.test.ts`    |     7 | The Title Case rule for every label on the screens                                                               |

Some of the tests exist because of a specific mistake that was found while building:

- An airliner (the MD-90) was on the helicopter list. A test now checks it is not.
- The country list on the settings page once held countries with no airports. A test now compares it to the airport file.
- Spreadsheet programs run cells that start with `=`, `+`, `-` or `@` as formulas. A test checks that the exports defuse
  them, and that ordinary negative numbers are left alone.

## What "simulated" means here

Most tests answer the app's requests from a **simulated platform** (`src/sim/platform.ts`) using **fixtures**
(`src/sim/fixtures.ts`). A fixture is a reply written by hand in the format the real service is documented to use.

This proves the parsers handle those formats and that the app behaves correctly when a service is slow, fails, or returns
nothing. It does **not** prove that a live service still answers in that format today. If a service changes its replies, these
tests will keep passing while the app breaks. Only a real run can catch that.

Two groups of tests use real data and not fixtures: the airport tests read the shipped `airports.bin.gz` (so a bad rebuild of
the airport file is caught), and `geo-units.test.ts` checks distances against well-known city pairs.

## The simulator

`/sim.html` on the dev server runs the whole app at device size on made-up traffic. It can fake an emergency squawk, empty
skies, failing services and missing photos (options are in the [developer guide](developer-guide.md#get-started)). It is how
the screens, the flash, and the dial and button behavior were checked without a device.

Its pictures carry a "SIMULATED PICTURE" watermark. Two images in `apps/plane-thing/screenshots/` that appear in the
README (`03-visually-verified.png` and `04-log-photos.png`) were taken from the simulator with invented aircraft and are not
photos of a real screen. Each carries a line along the bottom saying so. The script that took them is not part of the
repository. The six `device-*.png` images are real captures from the owner's Car Thing (see below).

The settings page was checked against a fake phone host that stands in for the companion app. That exercised the export
flow, but it is not the companion app.

## Real-device results so far

These are the owner's own reports, not measurements. No tool recorded them.

- **When and on what.** About one day of driving, reported on 2026-11-05, on the build made just before the app was renamed.
  The code in the published version differs from that build only in the app's name, which appears in eight files.
- **Overall.** He reported that it worked well on the road.
- **Photos.** Photos of the actual aircraft appeared a second or two after a silhouette, and a photo credited to
  Planespotters.net was seen on the device. So at least some Planespotters requests are accepted through the phone's
  connection.
- **Bluetooth.** The link between the Car Thing and the phone dropped at times. The owner believes this is a bridgething
  matter and not a Plane Thing one. That has not been investigated, and it is his observation, not a finding.
- **Not covered.** He did not work through the checklist, so nothing else is claimed. Exports, touch, the emergency alert,
  the Arrivals screen and the log across restarts are not confirmed.

**Version 0.2.3.** The new photo layout was checked in the simulator only (Overhead with an exact photo and with a type
photo, and the Visually Verified view). All the simulator's sample photos have the usual shape, so the blurred edges for an
odd-shaped photo have not been seen, on the simulator or the device. Whether the blur is slow on the Car Thing is not known.
The README and store pictures were taken with 0.2.0 and show the old, cropped photo layout.

**Version 0.2.2, pictures taken on 2026-11-10.** The owner captured six screens from his Car Thing with `bun run shot`
(Overhead, Radar, the Radar list, Watchlist, Log & Photos and Arrivals), with the device running the 0.2.0 build and the
Location setting on Fixed Place at JFK airport. Claude looked at each picture. What they show, and nothing more: the Fixed
Place setting works on a real device once the numbers are typed correctly (a first attempt with a mistyped value fell back to
the phone's GPS without saying so); every one of those six screens draws with live data; a photo from Planespotters loaded on
Overhead; and Arrivals listed five flights, all with "Origin Unknown". The spotter log gained about ten New York aircraft
while the fixed place was on. Version 0.2.2 itself changes only the pictures and was not installed on a device.

**Version 0.2.1.** Only the store tagline in `manifest.json` changed from 0.2.0, plus the version number and changelog. It
was not installed on a device, so the 0.2.0 results below are taken to apply to it, and that is an assumption.

**Version 0.2.0, reported on 2026-11-10** (a build installed from the project files by the owner on his own Car Thing):

- **Worked, as he reported it:** the five-tab bar with the wider Log & Photos tab; pressing Back on Overhead to mark a plane
  Visually Verified, and again for Already Marked; opening a plane from the Radar; the Log & Photos screen; and the look-here
  card.
- **Photo view.** A plane marked straight after it appeared showed "No Photo Saved" in the Visually Verified view. On a retest,
  with another plane whose photo had already loaded, the plane and its photo were recorded correctly. So saving and showing a
  photo works when the photo has loaded first. Why the first plane had no photo was not determined.
- **Not recorded separately:** whether the look-here card used the car's heading while moving, or only the compass fallback.

## What has not been tested

- **Live services.** No automated test calls adsb.lol, airplanes.live, adsb.fi, Planespotters, airport-data.com, Wikimedia
  Commons or the FAA. The owner's drive shows Planespotters answered at least some requests.
- **Marking a plane before its photo has loaded.** The app is meant to save the photo when it arrives. That has not been seen
  working on a real device. How many saved photos the Car Thing can hold has not been measured either.
- **Most of the real device.** Apart from the drives and checks above, nobody has gone through the buttons and dial, the recessed button,
  touch, startup time, or how the app behaves when the device sleeps or another app is shown.
- **The phone.** Location sharing, the settings page inside the companion app, and the actual download or copy of an export.
- **Opening an export in other tools.** The CSV and KML have not been opened in a spotting logbook, a spreadsheet or a
  mapping program on a real computer.
- **Long runs.** Memory use and log growth over many hours of driving.
- **Accessibility and photosensitivity.** The emergency flash is slower than three flashes a second by design, but it has not
  been reviewed by anyone qualified.
- **Other devices and browsers.** The app targets the Car Thing's kiosk browser only.

## Reporting a result

If you try the app on a real Car Thing, please fill in the
[device test report](https://github.com/tomarlowe/plane-thing/issues/new?template=device_test_report.yml), even if
everything worked. A "worked for me on this setup" is useful.
