# Research: sources/gcc/gcc/cppdefault.h

## Purpose
`cppdefault.h` defines the data contract for GCC's default preprocessor include paths and exports the configured-prefix globals used by path and relocation logic.

## Important APIs/data structures
- `struct default_include`:
  - `fname`: directory path.
  - `component`: owning installation component, used by path update logic.
  - `cplusplus`: C++-only or standard-library selector flag.
  - `cxx_aware`: marks directories whose headers do not need `extern "C"` wrapping in C++ mode.
  - `add_sysroot`: whether the path is rooted under `cpp_SYSROOT`.
  - `multilib`: whether to append `-imultilib` or `-imultiarch` suffixes.
- Exported globals:
  - `cpp_include_defaults[]`
  - `cpp_GCC_INCLUDE_DIR`, `cpp_GCC_INCLUDE_DIR_len`
  - `cpp_PREFIX`, `cpp_PREFIX_len`
  - `cpp_EXEC_PREFIX`
  - `gcc_exec_prefix`
- `bool cpp_relocated(void)`: reports whether runtime relocation is active.

## Control flow
The header itself has no runtime flow. It defines a stable data shape used elsewhere to:
1. enumerate default include directories,
2. annotate how each path should be interpreted,
3. expose prefix data needed for relocation-aware path rewriting.

## Dependencies
- Paired directly with [sources/gcc/gcc/cppdefault.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cppdefault.cc:1).
- Comments reference `update_path` in `prefix.cc`, which consumes the `component` metadata.

## Integration points
- Included by code that constructs include search paths for `#include` resolution.
- The `default_include` fields are an ABI-like contract within GCC; front-end and driver code depend on the flag meanings remaining stable.

## Risks
- The compact `char` flag fields encode multiple behaviors, so consumers must interpret them consistently.
- The overloaded `cplusplus` and `multilib` fields carry more than boolean semantics; casual simplification would lose standard-library or multiarch behavior.
- Because this header exports globals rather than accessor functions, initialization and linkage expectations are fixed by the implementation.

## Test/build signals
- Build signal: any mismatch between declarations here and definitions in `cppdefault.cc` is immediately link-visible.
- Runtime behavior is validated indirectly by include-path resolution tests, relocation tests, and target-specific preprocessing suites.
