# Changelog

## 4.1.0 - 2026-12-11

### Deprecated
- Deprecated Calendar Links in favour of [Forest](https://verbb.io/craft-plugins/forest), which is also free. Calendar Links will remain available for Craft 5, but it won't be released for Craft 6. See [Other Plugins](https://verbb.io/craft-plugins/forest/docs/v1/get-started/other-plugins#calendar-links) to compare the Calendar Links and Forest syntax.

## 4.0.2 - 2026-09-14

### Changed
- Align documentation filenames with page titles and update internal links.
- Updated documentation for clearer, more consistent guidance.

## 4.0.1 - 2025-07-18

### Changed
- Update English translations.

## 4.0.0 - 2024-05-11

### Changed
- Now requires PHP `8.2.0+`.
- Now requires Craft `5.0.0+`.

## 3.0.1 - 2025-07-18

### Changed
- Update English translations.

## 3.0.0 - 2022-07-19

### Changed
- Now requires PHP `8.0.2+`.
- Now requires Craft `4.0.0+`.

## 2.0.2 - 2022-07-19

### Added
- Add `link.webOutlook()`.

### Changed
- Remove `CalendarLink` model to rely on `Spatie\CalendarLinks\Link`.

## 2.0.1 - 2022-07-19

### Added
- Add `allDay` option to link generation. (thanks @nflorentin).

## 2.0.0 - 2022-07-18

> {note} The plugin’s package name has changed to `verbb/calendar-links`. Calendar Links will need be updated to 2.0 from a terminal, by running `composer require verbb/calendar-links && composer remove superbig/craft3-calendarlinks`.

### Changed
- Migration to `verbb/calendar-links`.
- Now requires Craft 3.7+.

## 1.0.1 - 2019-02-15

### Fixed
- Fixed Craft dependency conflict for 3.1

## 1.0.0 - 2017-11-04

### Added
- Initial release
