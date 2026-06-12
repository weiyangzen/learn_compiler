# Research: sources/gcc/gcc/config/nvptx/nvptx-c.cc

## Purpose
This file implements NVPTX-specific C front-end preprocessor builtins and assertions so source code can detect target architecture, stack model, SIMT mode, and PTX ISA version.

## Important APIs/data structures
- `nvptx_cpu_cpp_builtins()`: the single exported function in this file.
- Emits assertions `machine=nvptx` and `cpu=nvptx`.
- Defines `__nvptx__`, optionally `__nvptx_softstack__` and `__nvptx_unisimt__`.
- Derives `__PTX_SM__=<sm>0` by iterating `nvptx-sm.def` through generated `TARGET_SMxx` macros.
- Defines `__PTX_ISA_VERSION_MAJOR__` and `__PTX_ISA_VERSION_MINOR__` using `ptx_version_to_number`.

## Control flow
The function emits fixed assertions/defines, conditionally emits mode-specific defines from target flags, scans the SM list to find the highest enabled `TARGET_SMxx`, and then emits PTX ISA major/minor macros from the configured version option.

## Dependencies
- C-family preprocessor interfaces in `c-family/c-common.h` and `c-family/c-pragma.h`.
- Target flags/macros such as `TARGET_SOFT_STACK`, `TARGET_UNIFORM_SIMT`, and generated `TARGET_SMxx`.
- `ptx_version_to_number`, declared in `nvptx-protos.h`.

## Integration points
- Called by the C front end when preprocessing/compiling for NVPTX.
- Makes architecture/version information visible to user code and system headers.

## Risks
- The `ptx_sm` string depends on the generated `TARGET_SMxx` ordering behaving as intended.
- Macro naming is part of the target contract; changing names would break user and runtime code.

## Test/build signals
- Preprocessor tests can validate all emitted macros for representative `-misa=` and PTX version selections.
- Correct inclusion of generated `nvptx-sm.def` derivatives is a build-time signal.

