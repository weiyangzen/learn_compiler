# Research: sources/gcc/libffi/src/x86/asmnames.h

## Purpose
This header centralizes assembler symbol-naming portability for the x86 libffi assembly sources. It abstracts user label prefixes, local-label spelling, PLT indirection, and function-end annotations across ELF, Mach-O, and other assemblers.

## Important APIs/data structures
- `C`, `C1`, `C2`: symbol concatenation helpers with optional `__USER_LABEL_PREFIX__`.
- `L`: local-label naming macro with Apple/non-Apple variants.
- `PLT`: expands to `X@PLT` on PIC ELF targets and plain `X` elsewhere.
- `ENDF`: emits ELF `.type`/`.size` directives when supported.

## Control flow
No runtime control flow exists; behavior is compile-time only. Preprocessor branches choose symbol spellings based on object format and relocation model.

## Dependencies
- Consumed by x86 assembly files such as `unix64.S`, `win64.S`, and the Intel-syntax variants.
- Depends on compiler/assembler-provided macros like `__USER_LABEL_PREFIX__`, `__APPLE__`, `__ELF__`, and `__PIC__`.

## Integration points
The macros let one assembly body target multiple assemblers and object formats without duplicating symbol spelling logic. `PLT` is especially important for calls to helpers like `abort` or closure inner functions from position-independent code.

## Risks
The header is tiny but global: a bad naming macro would break every external symbol reference in the x86 assembly backend. It is also part of unwind/debug correctness on ELF because `ENDF` emits function size metadata.

## Test/build signals
The primary signal is successful assembly and linking of the x86 backend on multiple toolchains. There are no runtime semantics here beyond ensuring generated symbols and relocations match what the paired C files expect.
