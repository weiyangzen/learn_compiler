# Research: sources/cmake/Modules/CMakeRustInformation.cmake

## Purpose
- Defines the baseline compilation, linking, emit-mode, and relocation-model behavior for Rust targets inside CMake.

## Important APIs/Data Structures
- Sets core language variables such as `CMAKE_Rust_OUTPUT_EXTENSION`, `CMAKE_Rust_EMIT_VALUES`, per-emit output suffixes, search-path/linker flags, and per-config flag initializers.
- A `block(PROPAGATE ...)` is used to probe and export `CMAKE_Rust_LINK_PIE_SUPPORTED`, `CMAKE_Rust_LINK_NO_PIE_SUPPORTED`, and the associated PIC/PIE option variables.
- Rule templates include `CMAKE_Rust_COMPILE_OBJECT`, `CMAKE_Rust_CREATE_STATIC_LIBRARY`, `CMAKE_Rust_CREATE_SHARED_LIBRARY`, and `CMAKE_Rust_LINK_EXECUTABLE`.

## Control Flow
- After loading `CMakeLanguageInformation`, the module shells out to `rustc --print relocation-models`.
- It parses the returned model list to decide whether `pic`, `pie`, and `static` relocation modes are available and maps those capabilities onto CMake compile/link option variables.
- If the probe fails, it hard-errors. Otherwise it initializes per-config flags, fills in default build rules only when unset, and marks the module as loaded.

## Dependencies
- Depends on the selected `CMAKE_Rust_COMPILER`, `execute_process`, `cmake_initialize_per_config_variable`, and generic language-information support.

## Integration Points
- Consumed by generator rule expansion for Rust libraries and executables.
- The PIC/PIE support variables are important for cross-language linking and toolchain feature checks.

## Risks
- The module assumes `rustc` supports `--print relocation-models`; incompatible or wrapper compilers fail configuration immediately.
- Supported emit modes are intentionally narrower than raw `rustc` capabilities, so advanced Rust outputs are not modeled here.

## Test/Build Signals
- Successful configuration requires a zero-exit relocation-model probe and populated Rust rule variables.
- Later build success depends on these templates matching the active crate type and linker expectations.
