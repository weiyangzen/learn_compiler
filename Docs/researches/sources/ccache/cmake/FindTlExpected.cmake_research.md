# Research: sources/ccache/cmake/FindTlExpected.cmake

## Purpose
This finder resolves the header-only `tl::expected` dependency used for error-return APIs inside ccache.

## Important APIs/Data Structures
- Search variable: `TLEXPECTED_INCLUDE_DIR`.
- Imported interface target: `dep_tlexpected`.
- Version parsing from `TL_EXPECTED_VERSION_*` macros in `tl/expected.hpp`.

## Control Flow
The module checks for a previously resolved dependency, honors `DEP_TLEXPECTED=BUNDLED`, otherwise looks for the header, validates its version, creates an interface imported target when acceptable, and prints a bundled fallback message otherwise.

## Dependencies
It depends on `register_dependency` and either a system header installation or a separate bundled-source mechanism.

## Integration Points
- Required unconditionally from `Dependencies.cmake`.
- `ccache_framework` links `dep_tlexpected` publicly because the type appears in public/internal interfaces such as `process_args`.

## Risks
As with other simple finders, bundled fallback is only declarative here; build correctness depends on bundled target creation elsewhere if no system install is present.

## Test/Build Signals
Configuration output indicating system or bundled resolution is the main signal. Compilation of code including `<tl/expected.hpp>` confirms the include path is valid.
