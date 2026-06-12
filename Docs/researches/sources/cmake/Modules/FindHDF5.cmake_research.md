# Research: sources/cmake/Modules/FindHDF5.cmake

## Purpose
`FindHDF5.cmake` is a full-featured finder for HDF5 that supports config-mode packages, wrapper-compiler interrogation, direct library/header probing, multiple language bindings, optional high-level APIs, parallel-vs-serial selection, and imported targets for both libraries and tools.

## Important APIs/Data Structures
Core outputs are `HDF5_FOUND`, `HDF5_VERSION`, `HDF5_INCLUDE_DIRS`, `HDF5_DEFINITIONS`, `HDF5_LIBRARIES`, `HDF5_HL_LIBRARIES`, `HDF5_IS_PARALLEL`, per-language `HDF5_<LANG>_*` variables, and imported targets such as `HDF5::HDF5`, `hdf5::hdf5`, `hdf5::hdf5_cpp`, `hdf5::hdf5_hl`, and `hdf5::h5diff`. Important helpers are `_HDF5_test_regular_compiler_*`, `_HDF5_invoke_compiler`, `_HDF5_parse_compile_line`, and `_HDF5_select_imported_config`.

## Control Flow
The module first validates requested components, derives the active language-binding set, and computes wrapper-compiler preference ordering, including `HDF5_PREFER_PARALLEL` and `HL` variants. It then tries config mode and, if successful, extracts locations and capabilities from imported upstream targets. If config mode fails, it tests whether the active project compilers already act as HDF5 wrappers via `try_compile`; otherwise it probes dedicated wrapper executables (`h5cc`, `h5pcc`, `h5c++`, `h5fc`, etc.), parses their `-show` output into include paths, definitions, and library names, and infers version/parallel support from `-showconfig`. If wrapper interrogation is unavailable or insufficient, it falls back to direct library/header discovery for each requested language and optional HL libraries. Finally it validates the aggregated result, constructs interface or imported targets, and exposes `h5diff` as an imported executable when found.

## Dependencies
Dependencies include `SelectLibraryConfigurations.cmake`, `FindPackageHandleStandardArgs`, wrapper compiler executables, `try_compile`, and numerous HDF5-specific install conventions. It also relies on environment/CMake hint `HDF5_ROOT` and build toggles such as `HDF5_USE_STATIC_LIBRARIES`.

## Integration Points
Projects use `find_package(HDF5 COMPONENTS ...)` to acquire language-specific include paths and link targets. The module integrates with both upstream HDF5 CMake packages and legacy wrapper-based installations, making it a bridge between modern and historic HDF5 distributions.

## Risks
This module has several distinct discovery engines, so divergence between them is a maintenance risk. Wrapper parsing is based on CLI output conventions and can break on vendor-customized installations. Cross-language version or parallel-mode mismatches only emit warnings, which can leave a project configured against an inconsistent mixed installation. The fallback direct search path also bakes in many naming conventions for static/shared/debug variants.

## Test/Build Signals
Strong signals are successful config-mode extraction, successful wrapper `try_compile` / `-showconfig` interrogation, consistent per-language version and parallel flags, and creation of imported targets for requested bindings. `HDF5_FIND_DEBUG` produces detailed trace output that is valuable for diagnosis. Failure modes include absent wrappers, missing language-specific headers or libs, invalid component names, and mismatched upstream target naming in old package configs.
