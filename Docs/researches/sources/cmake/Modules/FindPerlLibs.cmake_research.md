# Research: sources/cmake/Modules/FindPerlLibs.cmake

## Purpose
`FindPerlLibs.cmake` locates the Perl development headers and `libperl`, deriving installation-specific directories and metadata from the Perl interpreter itself.

## Important APIs/data structures
- Public entrypoint: `find_package(PerlLibs [<version>])`.
- Result variables: `PerlLibs_FOUND`, `PerlLibs_VERSION`.
- Derived metadata variables: `PERL_SITESEARCH`, `PERL_SITEARCH`, `PERL_SITELIB`, `PERL_VENDORARCH`, `PERL_VENDORLIB`, `PERL_ARCHLIB`, `PERL_PRIVLIB`, `PERL_UPDATE_ARCHLIB`, `PERL_UPDATE_PRIVLIB`, `PERL_EXTRA_C_FLAGS`.
- Cache variables: `PERL_INCLUDE_PATH`, `PERL_LIBRARY`, `PERL_EXECUTABLE`.
- Compatibility outputs: `PERL_INCLUDE_DIR`, `PERL_INCLUDE_DIRS`, `PERL_LIBRARIES`, `PERL_VERSION`.
- Internal helper function: `perl_get_info(...)`.

## Control flow
The module begins by including `FindPerl.cmake`, which establishes `PERL_EXECUTABLE` and `Perl_VERSION`. It copies that version into `PerlLibs_VERSION`. If the interpreter exists, it repeatedly invokes `perl -V:<tag>` through `perl_get_info()` to collect installation layout variables and compiler flags.

It then derives candidate library names from `libperl`, with special handling for CYGWIN/MSYS where `perl -V:libperl` may name a shared object instead of the import library. Using the discovered arch/update library roots and some hardcoded UNIX fallback patterns, it calls `find_path()` for `perl.h` and `find_library()` for the Perl library.

Finally, `find_package_handle_standard_args()` validates the header/library pair and the requested version. The module populates standardized compatibility variables afterward.

## Dependencies
- `FindPerl.cmake`.
- `FindPackageHandleStandardArgs.cmake`.
- An operational Perl interpreter capable of answering `-V:<tag>` queries.

## Integration points
- This module bridges runtime Perl metadata into build-time header/library discovery.
- Consumers building XS or embedded-Perl integrations can use `PERL_INCLUDE_DIRS`, `PERL_LIBRARIES`, and `PERL_EXTRA_C_FLAGS`.
- The result depends directly on the interpreter instance found by `FindPerl.cmake`.

## Risks
- Header/library discovery assumes the development files match the interpreter chosen earlier; mixed installations can break this.
- `perl -V` output tags are treated as authoritative and regex-parsed, so unusual Perl builds may expose incompatible formats.
- Search paths are still partly hardcoded around common UNIX layouts.

## Test/build signals
- `perl_get_info()` success on multiple `-V:<tag>` probes is the key metadata signal.
- `find_path(PERL_INCLUDE_PATH perl.h)` and `find_library(PERL_LIBRARY ...)` are the core build-availability signals.
- Final standardized outputs (`PERL_INCLUDE_DIRS`, `PERL_LIBRARIES`) indicate consumable integration state.
