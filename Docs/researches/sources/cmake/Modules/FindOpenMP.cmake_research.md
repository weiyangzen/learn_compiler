# Research: sources/cmake/Modules/FindOpenMP.cmake

## Purpose
`FindOpenMP.cmake` detects compiler-level OpenMP support for enabled or requested languages (`C`, `CXX`, `CUDA`, `Fortran`). It does not find a standalone package in the usual header/library-only sense; instead it probes compiler flags, implicit link requirements, include directories, and OpenMP standard version support, then exports language-specific imported interface targets like `OpenMP::OpenMP_C`.

## Important APIs/data structures
- Public entrypoint: `find_package(OpenMP [<version>] [COMPONENTS <langs>...])`.
- Exported variables per language: `OpenMP_<lang>_FOUND`, `OpenMP_<lang>_FLAGS`, `OpenMP_<lang>_LIB_NAMES`, `OpenMP_<lang>_LIBRARIES`, `OpenMP_<lang>_INCLUDE_DIRS`, `OpenMP_<lang>_SPEC_DATE`, `OpenMP_<lang>_VERSION`.
- Aggregate variables: `OpenMP_FOUND`, `OpenMP_VERSION`.
- Imported targets: `OpenMP::OpenMP_<lang>`.
- Core helpers:
  - `_OPENMP_FLAG_CANDIDATES(LANG)`: maps compiler IDs to candidate flags.
  - `_OPENMP_PREPARE_SOURCE(...)`: chooses test source template by language.
  - `_OPENMP_GET_FLAGS(...)`: runs `try_compile`, parses implicit link info, and discovers OpenMP libs.
  - `_OPENMP_GET_SPEC_DATE(...)`: compiles a version probe binary and extracts `_OPENMP` date.
  - `_OPENMP_SET_VERSION_BY_SPEC_DATE(LANG)`: converts spec dates to OpenMP versions.
- Internal test source strings:
  - `OpenMP_C_CXX_TEST_SOURCE`
  - `OpenMP_Fortran_TEST_SOURCE`
  - version probe sources for C/C++ and Fortran.

## Control flow
The module starts by deriving candidate flags from `CMAKE_<lang>_COMPILER_ID`, with platform-specific branches for MSVC, Intel variants, Apple Clang, NVCC host compilation, LLVM Flang, and others. `_OPENMP_GET_FLAGS` iterates through those candidates and `try_compile`s a small program. On success it captures the working flag and, where possible, parses verbose linker output via `CMakeParseImplicitLinkInfo.cmake` to infer implicit OpenMP runtime libraries and library search paths.

For Apple Clang, Windows Clang, and LLVM Flang, the function has separate fallback paths that explicitly search for `libomp` and retry compilation with discovered headers or modules. For Fortran, the module probes both `use omp_lib` and `include 'omp_lib.h'` forms, recording whether the module/header interface exists.

After flag discovery, the module optionally runs a second compile to produce a small binary that prints the OpenMP spec date, then maps that date to a version string. It invokes `find_package_handle_standard_args()` first for each language component and then again for the aggregate `OpenMP` package. Successful components get imported interface targets populated with compile options, include directories, and link libraries.

## Dependencies
- `CMakeParseImplicitLinkInfo.cmake` to extract implicit link libraries from verbose compiler output.
- `FindPackageHandleStandardArgs.cmake` for standardized result and version handling.
- CMake built-ins: `try_compile`, `find_library`, `execute_process`, `file(STRINGS)`, `add_library`.
- Enabled project languages are mandatory input; if none of `C`, `CXX`, `CUDA`, or `Fortran` are loaded, the module sends an error.

## Integration points
- Consumers usually call `find_package(OpenMP)` and link `OpenMP::OpenMP_<lang>`.
- Compiler-specific cache inputs such as `OpenMP_<lang>_FLAG` and `OpenMP_<lang>_INCLUDE_DIR` can override probing behavior.
- `OpenMP_RUNTIME_MSVC` alters the generated MSVC flag form.
- Other modules can rely on `OpenMP_VERSION` or language-specific `_FOUND` variables when gating feature use.

## Risks
- Detection is probe-heavy and depends on compiler behavior, verbose-link output formats, and implicit-link parsing; unusual toolchains can fail even when OpenMP is usable.
- The spec-date-to-version mapping is manual, so future OpenMP revisions require maintenance.
- Fortran detection is split between module and header modes; nonstandard compiler packaging may bypass both.
- Cache reuse of discovered flags/libs can preserve stale results across toolchain changes.

## Test/build signals
- Positive signal: `try_compile` of OpenMP test sources succeeds for a language.
- Version signal: the compiled version probe emits `INFO:OpenMP-date[...]`, which is parsed into `OpenMP_<lang>_SPEC_DATE`.
- Build integration signal: imported targets carry `INTERFACE_COMPILE_OPTIONS`, optional `INTERFACE_LINK_OPTIONS`, `INTERFACE_INCLUDE_DIRECTORIES`, and `INTERFACE_LINK_LIBRARIES`.
- Failure signal: final `find_package_handle_standard_args(OpenMP ...)` marks missing requested language components or emits an error when no supported language is enabled.
