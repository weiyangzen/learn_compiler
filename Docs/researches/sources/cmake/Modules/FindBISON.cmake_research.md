# Research: sources/cmake/Modules/FindBISON.cmake

## Purpose

`FindBISON.cmake` finds the Bison parser generator executable and, when found, provides the `bison_target()` macro for generating parser sources, optional headers, and optional report files as build-time custom commands.

## Important APIs/Data Structures

- Tool discovery:
  `find_program(BISON_EXECUTABLE NAMES bison win-bison win_bison)`.
- Version detection:
  `execute_process(COMMAND ${BISON_EXECUTABLE} --version ...)` with regex parsing for GNU Bison and Bison++ output formats.
- Public build helper:
  `BISON_TARGET(Name Input Output [...])`.
- Internal option macros used by `BISON_TARGET`:
  `BISON_TARGET_option_extraopts`, `BISON_TARGET_option_defines`, `BISON_TARGET_option_report_file`, and `BISON_TARGET_option_verbose`.
- Generated metadata variables:
  `BISON_<name>_DEFINED`, `_INPUT`, `_OUTPUT_SOURCE`, `_OUTPUT_HEADER`, `_OUTPUTS`, `_OPTIONS`, and deprecated `_COMPILE_FLAGS`.
- Result handling:
  `find_package_handle_standard_args(BISON REQUIRED_VARS BISON_EXECUTABLE VERSION_VAR BISON_VERSION)`.

## Control Flow

- The module first locates the executable and marks its cache entry advanced.
- If found, it temporarily forces `LC_ALL=C` before running `bison --version` so that version-output parsing remains locale-stable.
- It extracts the version using regexes that recognize both Bison++ and GNU Bison output variants.
- The public `BISON_TARGET` macro parses legacy and modern options:
  `DEFINES_FILE`, `VERBOSE`, `REPORT_FILE`, `OPTIONS`, and deprecated `COMPILE_FLAGS`.
- Helper macros derive the generated header path, verbose report path, and any extra copy command needed for deprecated `VERBOSE [file]` behavior.
- `BISON_TARGET` accounts for `CMP0088` when choosing the working directory and how to interpret relative paths.
- Before creating the main custom command, it computes parent directories for all generated outputs and prepends a `cmake -E make_directory` step because Bison itself cannot create output directories.
- The main `add_custom_command()` invokes `${BISON_EXECUTABLE}` with the accumulated options and records all generated outputs.
- Finally, the macro exports per-target variables so callers can add generated sources to targets without re-deriving paths.

## Dependencies

- Built-in CMake commands:
  `find_program`, `execute_process`, `cmake_parse_arguments`, `add_custom_command`, `cmake_path(GET ... PARENT_PATH ...)`, and policy queries.
- Support module:
  `FindPackageHandleStandardArgs`.
- External runtime tool:
  a working `bison` binary.
- Policy interaction:
  `CMP0088` determines whether Bison runs in the source or binary directory.

## Integration Points

- Projects integrate via `find_package(BISON)` and conditionally call `bison_target(...)` to generate parser sources during the build.
- Generated file lists are designed to feed directly into `add_executable()` or `add_library()` source lists.
- The module complements `FindFLEX`, matching the common parser/scanner toolchain pattern in compiler-oriented builds.

## Risks

- The API still carries deprecated `COMPILE_FLAGS` and `VERBOSE [file]` forms, so callers can rely on behavior that newer code should avoid.
- Relative-path behavior is policy-sensitive through `CMP0088`; mixed policy settings can shift where generated files appear.
- Version parsing depends on the exact `--version` text format. Unsupported downstream Bison variants may be detected as present but yield no `BISON_VERSION`.
- Usage validation is fairly strict and reports only a generic `"Usage"` error for malformed argument shapes.

## Test/Build Signals

- Positive configure signal:
  `BISON_FOUND` true with `BISON_EXECUTABLE` and usually `BISON_VERSION`.
- Positive build signal:
  generated parser, optional header, and optional report files appear as `add_custom_command()` outputs.
- Negative configure signal:
  failure from `find_package_handle_standard_args()` if the executable is absent, or `message(SEND_ERROR ...)` if `bison --version` exits unsuccessfully.
- Negative build signal:
  missing generated outputs or failure of the custom command invocation indicates that the discovered Bison executable is not usable with the requested options.
