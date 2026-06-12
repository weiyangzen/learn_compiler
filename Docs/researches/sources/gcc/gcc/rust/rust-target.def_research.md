# Research: sources/gcc/gcc/rust/rust-target.def

## Purpose
Defines the Rust frontend's target hook vector using GCC's target-hook macro language. It declares which target-specific callbacks a backend may provide to populate Rust target configuration data.

## Important APIs/data structures
- `HOOK_VECTOR(TARGETRUSTM_INITIALIZER, gcc_targetrustm)`: starts the Rust target-hook struct/vector definition.
- `HOOK_TYPE` set to `"Rust Target Hook"`.
- `HOOK_PREFIX` set to `"TARGET_"`.
- Declared hooks:
  - `rust_cpu_info`: emit CPU/environment info through `rust_add_target_info`
  - `rust_os_info`: emit OS-related target info through `rust_add_target_info`
- `HOOK_VECTOR_END(C90_EMPTY_HACK)`: closes the hook vector definition.

## Control flow
There is no runtime control flow in the file itself. At compile/generation time it expands into members or initializer tables depending on the surrounding macro environment. At runtime, frontend initialization calls the resulting function pointers through `targetrustm`.

## Dependencies
- Includes `target-hooks-macros.h`.
- Depends on `rust_add_target_info` being provided elsewhere.

## Integration points
- `rust-target.h` includes this file under struct-declaration macros.
- `Session::init()` calls `targetrustm.rust_cpu_info()` and `targetrustm.rust_os_info()` to populate `TargetOptions`.
- Backend targets can override these hooks to expose Rust `cfg` data such as architecture, OS, and features.

## Risks
- Only two hooks are defined, so target integration is intentionally narrow; missing target facts must be derived elsewhere.
- Because this is a macro-definition file, editing shape or ordering can break generated hook structs subtly.

## Test/build signals
- Build-time generation/linkage is the main signal.
- Runtime integration is observable through dumped target options and cfg behavior populated during session initialization.
