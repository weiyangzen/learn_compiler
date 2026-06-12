# Research: sources/gcc/gcc/genversion.cc

## Purpose

`genversion.cc` is a tiny build-time generator that emits `version.h` for GCC. It converts configured version macros into preprocessor definitions for `version_string`, `pkgversion_string`, `bug_report_url`, `GCC_major_version`, and the packed four-byte `GCOV_VERSION`.

## Important APIs/data structures

- `main`: the only function; all logic is inline.
- Local version fields:
  - `major`
  - `minor`
  - `phase`
  - `v[4]`
  - `version`
  These assemble the gcov version token described in `gcov-io.h`.
- Preprocessor inputs from the build configuration:
  - `BASEVER`
  - `DATESTAMP`
  - `DEVPHASE`
  - `REVISION`
  - `PKGVERSION`
  - `BUGURL`

## Control flow

1. Parse `BASEVER` into `major` and optional `minor` using `strtoul`.
2. Normalize development phase:
   - empty string and `"prerelease"` both map to `'*'`
   - trunk-like development uses the first byte of `DEVPHASE` (for example `"experimental"` -> `'e'`)
3. Pack the 4-character gcov version into a 32-bit integer by shifting `v[0..3]`.
4. Print a complete `version.h` header to stdout.
5. Return success unconditionally if printing completed.

## Dependencies

- Build-system configuration via `bconfig.h`
- Standard runtime support via `system.h`
- The file does not depend on the rest of GCC's front-end or backend machinery.

## Integration points

- Invoked by the build to generate `version.h`.
- The emitted `GCOV_VERSION` is consumed by gcov/gcov-using code paths that require a stable on-disk format tag.
- `version_string`, `pkgversion_string`, and `bug_report_url` become visible across compiler diagnostics and branding paths.

## Risks

- Version parsing assumes a `major[.minor]` layout; nonstandard `BASEVER` content would produce malformed output.
- `v[2] = minor + '0'` encodes only a single decimal digit for the minor version in the gcov token, matching GCC's format contract but making the encoding intentionally narrow.
- The file performs direct stdout emission without extra validation; upstream macro values must already be sanitized for C string emission.

## Test/build signals

- Build failures are straightforward: this file either compiles and prints a header or it does not.
- Output stability is important because changes affect generated headers and any code comparing `GCOV_VERSION`.
- The source comments explicitly tie behavior to `gcov-io.h`, so format regressions should be checked against gcov versioning expectations during bootstrap or test-suite updates.
