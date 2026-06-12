# Research: sources/gcc/gcc/config/i386/amxcomplexintrin.h

## Purpose
This header adds AMX-COMPLEX intrinsics for complex FP16 matrix operations. It exposes wrappers for the `tcmmimfp16ps` and `tcmmrlfp16ps` instructions.

## Important APIs/data structures
The public macros are `_tile_cmmimfp16ps` and `_tile_cmmrlfp16ps`, each backed by a corresponding `_internal` inline-assembly macro. The header conditionally enables `amx-complex` and limits support to `__x86_64__`.

## Control flow
The file enforces inclusion through `<immintrin.h>`, enables the target feature if needed, defines two instruction macros, and then restores options. All behavior is compile-time; the macros directly emit instructions with tile register operands.

## Dependencies
Dependencies include GNU inline assembly, x86_64 AMX tile support, and assembler/compiler recognition of the AMX complex mnemonics.

## Integration points
This header integrates into the same AMX intrinsic umbrella as the BF16/INT8/TF32 headers. It is intended for low-level code that manages AMX tile registers explicitly.

## Risks
Because the instructions are new and specialized, tooling lag is a practical risk. The macros also expose register-level programming directly, so misuse can compile into invalid or semantically incorrect tile operations without much type safety.

## Test/build signals
Compile/assemble success on x86_64 with `amx-complex` support is the primary signal. Focused tests should verify pragma-based feature enabling and emitted `tcmmimfp16ps`/`tcmmrlfp16ps` instructions.
