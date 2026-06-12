# Research: sources/ccache/cmake/FindDoctest.cmake

## Purpose
This finder resolves the doctest header dependency for unit tests, with support for local headers or downloading a pinned upstream header when allowed.

## Important APIs/Data Structures
- Search variable: `DOCTEST_INCLUDE_DIR`.
- Imported target: `dep_doctest`.
- Helper API: `add_header_only_library`.
- Metadata output: `_doctest_origin`, `_doctest_version_string`, `register_dependency(...)`.

## Control Flow
The module returns early if already found, then decides between download and local discovery based on `DEPS` and `DEP_DOCTEST`. For local installs it parses version macros from `doctest.h`, creates an interface target if suitable, and otherwise either downloads the header in `AUTO` mode or fatally errors in strict local mode.

## Dependencies
It depends on `Utils.cmake` helper functions and on network access when download mode is used.

## Integration Points
- Enabled only when `ENABLE_TESTING` is on in `Dependencies.cmake`.
- Supplies test targets with `dep_doctest`.

## Risks
Unlike some other finders, this module can perform real downloads during configure, so offline reproducibility depends on `DEPS=LOCAL`. Header-only dependency pinning reduces variability but still ties configure success to upstream URL availability when downloading.

## Test/Build Signals
Successful configuration with a registered doctest origin and the ability to compile tests are the practical signals.
