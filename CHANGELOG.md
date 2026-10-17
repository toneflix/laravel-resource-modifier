# Changelog

All notable changes to `laravel-resource-modifier` will be documented in this file

## 2.0.0 - 2026-10-17

### What's Changed

feat: add Laravel 13 support and move to the toneflix vendor

- Renamed the package from `toneflix-code/laravel-resource-modifier` to `toneflix/laravel-resource-modifier`
- Renamed the namespace from `ToneflixCode\ResourceModifier` to `Toneflix\ResourceModifier`
- Require PHP `^8.3|^8.4` and Illuminate `^12.0|^13.0`
- Upgraded dev tooling to Testbench `^10.11|^11.1` and Pest `^4`
- Updated the README and CI matrix for Laravel 12 and 13

#### Upgrading

```bash
composer remove toneflix-code/laravel-resource-modifier
composer require toneflix/laravel-resource-modifier:^2.0

```
Then replace `ToneflixCode\ResourceModifier` with `Toneflix\ResourceModifier` in your imports and published config. This release requires Laravel 12 or 13 and PHP 8.3 or later.

**Full Changelog**: https://github.com/toneflix/laravel-resource-modifier/compare/1.1.5...2.0.0

## v1.1.5 - 2025-03-18

### What's Changed

* Adds support for Laravel 12

**Full Changelog**: https://github.com/toneflix/laravel-resource-modifier/compare/1.1.4...1.1.5

## v1.1.4 - 2025-01-19

### What's Changed

* Add support for mapped collection metadata.
* Bump codecov/codecov-action from 4.6.0 to 5.1.2 by @dependabot in https://github.com/toneflix/laravel-resource-modifier/pull/5

**Full Changelog**: https://github.com/toneflix/laravel-resource-modifier/compare/1.1.3...1.1.4

## 1.1.3 - 2025-01-07

**Full Changelog**: https://github.com/toneflix/laravel-resource-modifier/compare/1.1.2...1.1.3

## v1.1.2 - 2024-09-22

- Add ability to convert none paginated collection resource to camel case.

**Full Changelog**: https://github.com/toneflix/laravel-resource-modifier/compare/1.1.1...1.1.2

## v1.1.1 - 2024-09-21

- [Set default value of `prefer_camel_casing` config to `false`.](https://github.com/toneflix/laravel-resource-modifier/commit/0802248e30f53e6b17f674bbe7784b6dbf56cced)

## 1.1.0 - 2024-09-21

- [Add ability to convert resource keys to camel case.](https://github.com/toneflix/laravel-resource-modifier/commit/8e03336c2011b38596338272eab873807df8a703)

## v1.0.0 - 2024-08-28

**Full Changelog**: https://github.com/toneflix/laravel-resource-modifier/commits/1.0.0

## 1.0.0 - 201X-XX-XX

- initial release
