# Research: sources/cmake/Modules/FindBacktrace.cmake

## Purpose

`FindBacktrace.cmake` detects whether the `backtrace(3)` API is available either from the default C library set or from an external support library such as `libexecinfo` or `libbacktrace`. It then exposes the header, include path, library list, and an imported target for downstream code that wants portable stack-trace support.

## Important APIs/Data Structures

- Header selection:
  `Backtrace_HEADER` is both an input override and an output describing which header should be included.
- Discovery primitives:
  `find_path(Backtrace_INCLUDE_DIR ...)` and `find_library(Backtrace_LIBRARY ...)`.
- Compile-time symbol check:
  `check_symbol_exists("backtrace" "<header>" _Backtrace_SYM_FOUND)`.
- Temporary probe-state management:
  `cmake_push_check_state(RESET)` / `cmake_pop_check_state()`.
- Result handling:
  `find_package_handle_standard_args(Backtrace REQUIRED_VARS ${_Backtrace_STD_ARGS})`.
- Exported variables:
  `Backtrace_FOUND`, `Backtrace_INCLUDE_DIRS`, `Backtrace_LIBRARIES`, `Backtrace_HEADER`, `Backtrace_INCLUDE_DIR`, and `Backtrace_LIBRARY`.
- Imported target:
  `Backtrace::Backtrace`, created as either `UNKNOWN IMPORTED` for an external library or `INTERFACE IMPORTED` when the symbol is provided by the default libraries.

## Control Flow

- The module includes helper modules and initializes `_Backtrace_STD_ARGS` to require only the include directory by default.
- It chooses an initial header candidate:
  the caller-provided `Backtrace_HEADER`, or `execinfo.h` otherwise.
- It searches for the header and mirrors the result into `Backtrace_INCLUDE_DIRS`.
- If `Backtrace_LIBRARY` was not already defined, the module first checks whether `backtrace()` is available without any extra library by compiling against the selected header and default link set.
- If that succeeds, it caches `Backtrace_LIBRARY` as an empty path and optionally emits a status message noting that the default libraries already provide the facility.
- If the default-library probe fails, the module tries external-library fallback:
  with the existing include path it looks for `execinfo`,
  otherwise it switches to `backtrace.h`, searches that header, and then searches for `backtrace`.
- In the external-library case, `_Backtrace_STD_ARGS` is expanded so the final package requires both the library and the include directory.
- The module finalizes `Backtrace_LIBRARIES`, caches `Backtrace_HEADER`, calls the standard-args helper, marks cache variables advanced, and creates `Backtrace::Backtrace` if found.

## Dependencies

- Support modules:
  `CMakePushCheckState`, `CheckSymbolExists`, and `FindPackageHandleStandardArgs`.
- Built-in CMake commands:
  `find_path`, `find_library`, `message`, `add_library`, `target_link_libraries`, and `target_include_directories`.
- Toolchain capability:
  successful compile/link checks are required to determine whether `backtrace()` exists in the default libraries.

## Integration Points

- Consumers can include the discovered header dynamically through `Backtrace_HEADER`, which is useful for generated config headers.
- Linking through `Backtrace::Backtrace` abstracts whether the API came from libc, `libexecinfo`, or `libbacktrace`.
- User overrides via `Backtrace_HEADER` or `Backtrace_LIBRARY` allow adaptation to nonstandard platforms without editing the module.

## Risks

- The search path branches encode platform assumptions:
  OpenBSD-style `libexecinfo` is tried before the separate `backtrace.h` / `libbacktrace` path.
- Because the module prefers compile-time symbol availability in the default libraries, it may hide which underlying implementation is being used unless callers inspect `Backtrace_LIBRARY`.
- Cross-compiling or limited try-compile environments can affect the symbol probe and therefore the selected branch.
- There is a likely implementation fragility in `__FetchContent_setupFindPackageRedirection`? Not relevant here. For this file, the main fragility is simply dependence on compile checks and header naming conventions.

## Test/Build Signals

- Positive signal:
  `Backtrace_FOUND` true, `Backtrace_HEADER` set, and `Backtrace::Backtrace` created.
- Pathless positive signal:
  an empty `Backtrace_LIBRARY` combined with success means `backtrace()` is available from the default library set.
- Negative signal:
  standard-args failure if the header cannot be found or, for external-library branches, if the supporting library is missing.
- Probe signal:
  success of `check_symbol_exists(backtrace ...)` is the strongest indication that the discovered header/link combination is actually usable.
