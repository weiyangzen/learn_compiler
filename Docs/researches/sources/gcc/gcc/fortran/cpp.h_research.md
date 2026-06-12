# Research: sources/gcc/gcc/fortran/cpp.h

## Purpose
`cpp.h` declares the Fortran preprocessor integration interface implemented by `cpp.cc`. It gives the rest of the front end a small lifecycle, option, dependency, and include-path API without exposing libcpp internals.

## Important APIs and Data Structures
- State queries: `gfc_cpp_enabled`, `gfc_cpp_preprocess_only`, `gfc_cpp_makedep`, and `gfc_cpp_temporary_file`.
- Dependency hooks: `gfc_cpp_add_dep` and `gfc_cpp_add_target`.
- Lifecycle hooks: `gfc_cpp_init_options`, `gfc_cpp_handle_option`, `gfc_cpp_post_options`, `gfc_cpp_init_0`, `gfc_cpp_init`, `gfc_cpp_preprocess`, and `gfc_cpp_done`.
- Include path hooks: `gfc_cpp_add_include_path` and `gfc_cpp_add_include_path_after`.
- The header mentions `struct cl_decoded_option` but does not define option storage itself.

## Control Flow
The header has no executable control flow, but the declaration order reflects the lifecycle: initialize option storage, handle individual options, post-process options and create cpp state, initialize output/main-file state, define built-ins/deferred macros, preprocess a source file, then finish and emit dependencies.

## Dependencies
Including code must have declarations for `bool`, `size_t`, and `struct cl_decoded_option`. The implementation depends on libcpp, diagnostics, include path, and dependency machinery, but those details are intentionally hidden here.

## Integration Points
This header is the boundary used by Fortran option processing and compilation startup/shutdown code to request preprocessing behavior. It also allows other front-end code to add dependency entries and targets after libcpp is active.

## Risks
- `gfc_cpp_handle_option` takes generic option-code and value data, so callers must pass the same option numbering expected by `cpp.cc`.
- Include path functions require malloc-owned, null-terminated paths according to the implementation.
- Lifecycle misuse, such as calling dependency hooks before cpp initialization, depends on implementation guards and may silently do nothing.

## Test and Build Signals
Build signals are signature consistency with `cpp.cc` and callers in option-processing code. Behavioral signals come from end-to-end preprocessing, dependency, and include path tests that exercise the declared lifecycle in the expected order.
