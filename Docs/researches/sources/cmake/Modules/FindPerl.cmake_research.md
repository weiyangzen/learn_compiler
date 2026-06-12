# Research: sources/cmake/Modules/FindPerl.cmake

## Purpose
`FindPerl.cmake` finds a Perl interpreter executable and determines its version for use by build steps or higher-level Perl library discovery.

## Important APIs/data structures
- Public entrypoint: `find_package(Perl [<version>])`.
- Result variables: `Perl_FOUND`, `Perl_VERSION`.
- Cache variable: `PERL_EXECUTABLE`.
- Backward-compatible variables: `PERL_FOUND`, `PERL_VERSION_STRING`, `PERL`.
- Included helpers: `FindCygwin.cmake`, `FindMsys.cmake`.

## Control flow
The module builds a platform-aware list of likely binary paths using Cygwin/MSYS install roots and, on Windows, ActivePerl registry keys plus conventional Strawberry/Perl locations. It resolves `PERL_EXECUTABLE` with `find_program()`.

If an executable is found, it first runs `perl -V:version` and parses `version='...'`. If that either fails or returns `UNKNOWN`, it falls back to parsing `perl -v` output using two regex forms. The discovered value becomes `Perl_VERSION` and legacy `PERL_VERSION_STRING`.

It then calls `find_package_handle_standard_args(Perl ...)`. There is a special case when `FindPerlLibs.cmake` includes this module: if `CMAKE_FIND_PACKAGE_NAME` is `PerlLibs`, it sets `FPHSA_NAME_MISMATCHED` temporarily to suppress the package-name mismatch warning.

## Dependencies
- `FindCygwin.cmake`
- `FindMsys.cmake`
- `FindPackageHandleStandardArgs.cmake`
- External Perl interpreter for version probing.

## Integration points
- `FindPerlLibs.cmake` depends on this module for interpreter discovery.
- Consumers can use `PERL_EXECUTABLE` in `execute_process()` or custom commands.
- The mismatch suppression logic is a direct integration point with older nested-find patterns.

## Risks
- Version parsing depends on Perl CLI output formats and carries compatibility regexes for older variants.
- The executable search may resolve a Perl distribution inconsistent with any separately installed Perl headers/libs.
- The module still exports legacy variables for compatibility, which increases surface area.

## Test/build signals
- `find_program(PERL_EXECUTABLE)` is the discovery signal.
- `execute_process()` on `-V:version` or `-v` provides version/build metadata.
- `find_package_handle_standard_args()` combines executable presence and optional version constraints into `Perl_FOUND`.
