# Research: sources/cmake/Tests/CompileFeatures/CMakeLists.txt

## Purpose
builds the large compile-features matrix, adding object libraries and feature-specific probes based on toolchain capabilities.

## Important APIs/Data Structures
- The `std_<LANG>` and `ext_<LANG>` lists act as the central data tables that drive which probe sources are instantiated.
- The `run_test()` macro records whether each known compile feature is buildable as an object library probe.
- `cmake_minimum_required()` is used directly in this file and drives the fixture behavior.
- `project()` is used directly in this file and drives the fixture behavior.
- `enable_language()` is used directly in this file and drives the fixture behavior.
- `set()` is used directly in this file and drives the fixture behavior.
- `if()` is used directly in this file and drives the fixture behavior.
- `endif()` is used directly in this file and drives the fixture behavior.
- `foreach()` is used directly in this file and drives the fixture behavior.
- `string()` is used directly in this file and drives the fixture behavior.
- `add_library()` is used directly in this file and drives the fixture behavior.
- `target_compile_features()` is used directly in this file and drives the fixture behavior.
- `${lang}` is a key variable reference that ties this script to the surrounding build or test environment.
- `${std}` is a key variable reference that ties this script to the surrounding build or test environment.

## Control Flow
- Configuration iterates over lists of standards, configurations, or subcases to register multiple targets from one template.
- Conditional branches gate behavior on generator, platform, language availability, or compiler capability.

## Dependencies
- References sibling or external path `${CMAKE_CURRENT_BINARY_DIR}/${feature}_test` as an input artifact.
- References sibling or external path `${CMAKE_CURRENT_SOURCE_DIR}/feature_test.${${lang}_ext}` as an input artifact.
- The file sits beside related fixture inputs such as `.gitattributes`, `CUDA_STANDARD_11.cu`, `CUDA_STANDARD_14.cu`, `CUDA_STANDARD_17.cu`, `CUDA_STANDARD_20.cu`.

## Integration Points
- The top-level `CompileFeatures/CMakeLists.txt` discovers and compiles this probe when the active toolchain advertises the relevant language mode or feature token.

## Risks
- The fixture is sensitive to generator-, platform-, and toolchain-specific behavior, so small upstream changes can flip expectations even when the script is unchanged.
- String or path matching logic can become brittle if generated output formats change.

## Test/Build Signals
- Successful target generation and compilation are part of the expected pass condition for this fixture.

