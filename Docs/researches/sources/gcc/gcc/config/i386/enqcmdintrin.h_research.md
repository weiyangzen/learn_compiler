# Research: sources/gcc/gcc/config/i386/enqcmdintrin.h

## Purpose
This header provides GCC wrappers for the ENQCMD instruction family, exposing queue-submission intrinsics to user code through `<x86gprintrin.h>`. It is a very small feature header that exists only to translate public intrinsic names into GCC builtins.

## Important APIs/data structures
- `_enqcmd(void *, const void *)`
- `_enqcmds(void *, const void *)`
- Feature guard macros: `_X86GPRINTRIN_H_INCLUDED`, `__ENQCMD__`, `__DISABLE_ENQCMD__`

## Control flow
1. Rejects direct inclusion unless the caller came through `<x86gprintrin.h>`.
2. If the translation unit is not already compiling with `__ENQCMD__`, it pushes options and enables `target("enqcmd")`.
3. Defines two always-inline wrappers that directly call `__builtin_ia32_enqcmd` and `__builtin_ia32_enqcmds`.
4. Restores the prior target options with `#pragma GCC pop_options`.

## Dependencies
- Depends on GCC x86 general-purpose intrinsic umbrella header conventions.
- Depends on GCC exposing `__builtin_ia32_enqcmd` and `__builtin_ia32_enqcmds`.
- No local data structures beyond guard macros.

## Integration points
- Used by user code that wants ENQCMD without compiling the whole translation unit for that ISA by default.
- Tied to backend builtin registration and codegen for the ENQCMD instructions.

## Risks
- If builtin signatures ever diverge from the public wrapper signatures, callers will see compile or ABI issues immediately.
- Because the intrinsic works on raw pointers, misuse is easy and correctness largely depends on caller discipline and platform support.
- Inclusion-order protection means downstream headers must keep the current umbrella-header structure.

## Test/build signals
- Main signal is successful compilation of code including `<x86gprintrin.h>` and invoking `_enqcmd`/`_enqcmds`.
- Backend tests should also confirm instruction selection when `enqcmd` is enabled.
