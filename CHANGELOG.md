# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 7.0.0.1 (WeCreateSolutions fork)

Fork of ActiveCampaign/postmark-php v7.0.0 (package name unchanged: `wildbit/postmark-php`), served by the WCS package
server until upstream releases Guzzle 8 support (ActiveCampaign/postmark-php#168). Fork versions add a fourth number
(`7.0.0.1`, `7.0.0.2`, ...) that goes up with every change of ours.

### Changed
- Allow PHP 8.5 (`~8.5` added to the php constraint).
- Allow Guzzle 8: `guzzlehttp/guzzle` `^7.8 || ^8.0`. The SDK only uses `Client::request()` with `http_errors` off,
  `getStatusCode()` and `getBody()`. A transport error (timeout, DNS) now throws Guzzle 8's exception class.

## [v7.0.0](https://github.com/ActiveCampaign/postmark-php/tree/v7.0.0)

### Added
- Full PHP 8.4 compatibility and support
- Explicit nullable parameter type declarations for better type safety

### Changed
- Upgraded PHPUnit from ^9 to ^10.0 for better PHP 8.4 compatibility
- Updated PHPDoc type annotations to match actual method signatures
- Fixed all implicit nullable parameter deprecation warnings in PHP 8.4

### Fixed
- Resolved 20+ PHP 8.4 deprecation warnings related to implicit nullable parameters
- Fixed PHPStan static analysis issues with type mismatches
- Corrected return type declaration for `processRestRequest()` method

### Technical Details
- Updated `PostmarkAdminClient.php` - Fixed 15+ method parameters with explicit nullable types
- Updated `PostmarkAttachment.php` - Fixed constructor and static method parameters
- Updated `WebhookConfiguration.php` and `WebhookConfigurationTriggers.php` - Fixed nullable parameters
- Updated various model classes with proper nullable type declarations
- All tests pass on PHP 8.1, 8.2, 8.3, and 8.4
- Zero deprecation warnings on PHP 8.4 