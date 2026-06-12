# Research: sources/cmake/Modules/FindICU.cmake

## Purpose
`FindICU.cmake` discovers ICU headers, libraries, executable tools, and selected data files, with component-aware imported targets and cross-platform name normalization for the many ICU subpackages.

## Important APIs/Data Structures
Public outputs include `ICU_FOUND`, `ICU_VERSION`, `ICU_INCLUDE_DIRS`, `ICU_LIBRARIES`, component-specific `ICU_<COMPONENT>_FOUND` and `ICU_<COMPONENT>_LIBRARIES`, a long set of `ICU_<PROGRAM>_EXECUTABLE` variables, and imported targets `ICU::<component>`. Internal collections `icu_programs` and `icu_data` drive bulk discovery, while `_ICU_FIND()` encapsulates the heavy search logic.

## Control Flow
`_ICU_FIND()` first resolves search roots from `ICU_ROOT` or `ENV{ICU_ROOT}`, then finds the include directory and parses `unicode/uvernum.h` for the version. It searches for ICU helper executables, then iterates requested components and maps component names to platform-appropriate release/debug library names, including special cases like `data` vs `dt` and `i18n` vs `in`. `SelectLibraryConfigurations.cmake` merges debug/release discoveries. The function also locates data files such as `Makefile.inc` and `pkgdata.inc`. After the function returns, `find_package_handle_standard_args` validates the include dir, aggregate library set, and requested components, and the success path constructs per-component imported targets.

## Dependencies
Dependencies are `FindPackageHandleStandardArgs`, `SelectLibraryConfigurations.cmake`, many ICU naming conventions, and optional `CMAKE_DL_LIBS` for the `uc` component on some platforms.

## Integration Points
Projects call `find_package(ICU COMPONENTS ...)` and link the resulting `ICU::<component>` targets. The module also surfaces tool executables for build steps that generate locale or conversion data.

## Risks
ICU's platform-specific naming is complex, and this module manually encodes several alias mappings, so packaging drift is a real risk. Requested components are mandatory through FPHSA component handling, which means even one stale or removed sublibrary can fail the whole package. The module only links `CMAKE_DL_LIBS` for `uc`, which assumes that dependency shape is stable.

## Test/Build Signals
Healthy runs show a parsed `ICU_VERSION`, populated component `FOUND` flags, located helper executables, and imported targets for each requested component. Failures usually stem from mismatched component names, incomplete ICU installs, or debug/release library naming differences on Windows.
