# Research: sources/cmake/Modules/FindOpenACC.cmake

## Purpose

`FindOpenACC.cmake` detects whether the currently configured compiler supports OpenACC and, if so, determines the correct compiler flags and approximate OpenACC specification version for each enabled language.

## Important APIs/data structures

- Public entry point: `find_package(OpenACC [<version>])`.
- Imported targets: `OpenACC::OpenACC_C`, `OpenACC::OpenACC_CXX`, `OpenACC::OpenACC_Fortran`.
- Per-language result variables:
  - `OpenACC_<lang>_FOUND`
  - `OpenACC_<lang>_FLAGS`
  - `OpenACC_<lang>_OPTIONS`
  - `OpenACC_<lang>_SPEC_DATE`
  - `OpenACC_<lang>_VERSION_MAJOR`, `_MINOR`, `_VERSION`
- Key helpers:
  - `_OPENACC_PREPARE_SOURCE`
  - `_OPENACC_GET_FLAGS_CANDIDATE`
  - `_OPENACC_GET_ACCEL_TARGET_FLAG`
  - `_OPENACC_GET_VERBOSE_FLAG`
  - `_OPENACC_GET_FLAGS`
  - `_OPENACC_GET_SPEC_DATE`
  - `_OPENACC_SET_VERSION_BY_SPEC_DATE`
- Embedded test sources are stored in string variables rather than separate files.

## Control flow

1. Define tiny source snippets that fail intentionally unless `_OPENACC` is defined, plus version-reporting snippets that print an `INFO:OpenACC-date[...]` marker.
2. For each loaded language, choose likely compiler flags based on `CMAKE_<LANG>_COMPILER_ID`, falling back to common candidates.
3. Try each candidate flag with `try_compile` until one works.
4. Optionally append accelerator-target and verbose-reporting flags depending on `OpenACC_ACCEL_TARGET` and `CMAKE_VERBOSE_MAKEFILE`.
5. Compile a version probe with the discovered flags, copy out the binary, and scrape the embedded spec date marker.
6. Translate known spec dates into coarse OpenACC versions.
7. Run `find_package_handle_standard_args` per language and synthesize overall `OpenACC_FOUND`.
8. Create imported targets that propagate compile and link options.

## Dependencies

- Includes `FindPackageHandleStandardArgs`.
- Uses `try_compile`, `file(STRINGS)`, compiler-ID checks, and generator expressions for imported targets.
- Assumes compiler support patterns for NVHPC, PGI, GNU, Cray, and Clang-family toolchains.

## Integration points

- Downstream targets link against `OpenACC::OpenACC_<lang>` to inherit the discovered flags.
- The module is tightly coupled to the current project compiler; it does not search separate SDKs or runtimes.
- `OpenACC_ACCEL_TARGET` lets callers request target-specific accelerator flags.

## Risks

- Detection is compiler-heuristic-based and only as good as the known flag tables.
- Version mapping is incomplete and date-based; unknown spec dates leave version variables unset even if support exists.
- `try_compile`-only validation confirms flag acceptance but does not validate runtime offload behavior.
- Imported target link options mirror compile flags, which is pragmatic but can be brittle for unusual toolchains.

## Test/build signals

- The primary build signal is successful `try_compile` of code that references `_OPENACC`.
- Version detection depends on scraping the copied probe binary for a sentinel string.
- `OpenACC_FOUND` becomes true if at least one language-specific detection succeeds.
