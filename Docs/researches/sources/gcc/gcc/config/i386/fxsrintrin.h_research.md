# Research: sources/gcc/gcc/config/i386/fxsrintrin.h

## Purpose
This header exposes the FXSAVE/FXRSTOR intrinsic API for saving and restoring x87/MMX/SSE architectural state. It is a thin builtin wrapper layer used through `<x86gprintrin.h>`.

## Important APIs/data structures
- `_fxsave(void *)`
- `_fxrstor(void *)`
- On x86-64: `_fxsave64(void *)`, `_fxrstor64(void *)`
- Guard macros: `_X86GPRINTRIN_H_INCLUDED`, `__FXSR__`, `__DISABLE_FXSR__`

## Control flow
1. Requires inclusion through `<x86gprintrin.h>`.
2. Temporarily enables `target("fxsr")` when needed.
3. Defines always-inline wrappers around the corresponding GCC builtins.
4. Adds 64-bit-only variants under `__x86_64__`.
5. Restores the previous target options.

## Dependencies
- Depends on GCC builtin support for `__builtin_ia32_fxsave*` and `__builtin_ia32_fxrstor*`.
- No local structs are defined; the memory image layout is implicit in the ISA and caller-provided buffer.

## Integration points
- Public API for low-level runtimes, kernels, or context-management code compiled with GCC.
- Coupled to backend instruction selection and to external callers that understand the FXSAVE area format.

## Risks
- The API works on raw pointers with ISA-defined alignment/layout requirements; misuse can corrupt saved state.
- 32-bit and 64-bit save-area expectations differ, so the `__x86_64__` split is semantically important.
- Runtime CPU/privilege assumptions are outside the header's control.

## Test/build signals
- Relevant signals are compile tests for inclusion and codegen tests verifying `fxsave`, `fxrstor`, `fxsave64`, and `fxrstor64` emission on supported targets.
