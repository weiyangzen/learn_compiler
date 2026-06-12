# Research: sources/gcc/gcc/jit/jit-target.def

## Purpose
This file declares the JIT-specific target hook vector in GCC’s macro-driven hook-definition format. It is the authoritative list of target hooks exposed by the JIT frontend.

## Important APIs/data structures
- `HOOK_VECTOR (TARGETJITM_INITIALIZER, gcc_targetjitm)`: begins the JIT target hook vector definition.
- `DEFHOOK(jit_register_cpu_target_info, ...)`: defines the main hook targets implement to populate CPU-related target info via `jit_add_target_info`.
- `HOOK_VECTOR_END (C90_EMPTY_HACK)`: closes the vector definition.
- Macro configuration: `HOOK_TYPE` and `HOOK_PREFIX`.

## Control flow
There is no runtime behavior here. The file is consumed by macro expansion to generate declarations, struct layout, and initializers for the `gcc_targetjitm` hook vector.

## Dependencies
- Depends on `target-hooks-macros.h` and the surrounding inclusion discipline expected by GCC hook-definition files.

## Integration points
- Included by `jit-target.h` to build the `gcc_targetjitm` struct layout.
- Paired with `jit-target-def.h` and target-provided overrides/defaults to produce the final `targetjitm` instance.
- Documents the contract used by `jit_target_init()` in `jit-target.cc`.

## Risks
- Macro-based definitions are concise but brittle; mistakes manifest as confusing generated-structure errors.
- The hook set is currently very small, so any expansion of JIT target behavior will likely modify this file and ripple into all targets.

## Test/build signals
- The main signal is successful hook-vector generation and linkage across targets.
- The embedded docstring makes expected runtime usage explicit, which helps align tests with `get_target_info` behavior.
