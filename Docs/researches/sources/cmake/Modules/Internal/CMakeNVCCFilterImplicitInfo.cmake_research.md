# Research: sources/cmake/Modules/Internal/CMakeNVCCFilterImplicitInfo.cmake

## Purpose
This macro removes CUDA toolkit include directories from CMake’s implicit system include set so device-code warnings are not suppressed unintentionally through implicit SYSTEM treatment.

## Important APIs/Data Structures
- Macro: `cmake_nvcc_filter_implicit_info(lang lang_var_)`.
- Reads `${lang_var_}TOOLKIT_INCLUDE_DIRECTORIES`.
- Mutates `CMAKE_<lang>_IMPLICIT_INCLUDE_DIRECTORIES`.

## Control Flow
If toolkit include directories were captured earlier, the macro removes each of them from the language’s implicit include directory list.

## Dependencies
- Depends on `cmake_nvcc_parse_implicit_info` having populated `${lang_var_}TOOLKIT_INCLUDE_DIRECTORIES`.

## Integration Points
- Runs after NVCC implicit include parsing and before final include-directory policy is fixed for CUDA compilation.

## Risks
- The behavior is policy-driven: users may need to re-add these paths explicitly as SYSTEM includes if desired.
- As a macro, it mutates caller scope directly.

## Test/Build Signals
- After invocation, CUDA toolkit include directories should no longer appear in `CMAKE_<lang>_IMPLICIT_INCLUDE_DIRECTORIES`.
