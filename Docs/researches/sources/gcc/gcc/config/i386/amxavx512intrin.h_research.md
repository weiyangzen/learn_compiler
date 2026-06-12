# Research: sources/gcc/gcc/config/i386/amxavx512intrin.h

## Purpose
This header exposes AMX-AVX512 tile-row conversion and movement intrinsics. It provides macro intrinsics implemented with inline assembly to move between tile registers and AVX-512 vector types such as `__m512`, `__m512bh`, and `__m512h`.

## Important APIs/data structures
Important APIs include `_tile_cvtrowd2ps`, `_tile_cvtrowd2psi`, `_tile_cvtrowps2bf16h`, `_tile_cvtrowps2bf16l`, `_tile_cvtrowps2phh`, `_tile_cvtrowps2phl`, `_tile_movrow`, and their immediate forms. The file relies on inline-assembly templates that reference tile registers `tmm0..tmm7` indirectly through macro parameters, and it conditionally enables `amx-avx512` with pragma push/pop.

## Control flow
The header validates inclusion through `<immintrin.h>`, conditionally enables the target feature, then defines statement-expression macros on `__x86_64__` that emit the specific tile instruction and return a vector value. The public macros are thin aliases over `_internal` helpers to keep a consistent surface.

## Dependencies
Dependencies include the immintrin umbrella header, GNU statement expressions, x86_64-only tile-register support, vector typedefs, and compiler support for the `amx-avx512` target feature and the listed mnemonics.

## Integration points
The header integrates with user code through `<immintrin.h>` and bypasses builtin wrappers by using inline assembly directly. It also depends on the assembler accepting the dual AT&T/Intel syntax alternatives embedded in the templates.

## Risks
This file is syntax-sensitive: the inline-assembly templates are dense and include immediate/register dual forms, so minor formatting mistakes would become assembler failures. Because it returns vector values from statement expressions, portability is intentionally narrow. Maintenance risk is also elevated because the instruction set is new and tooling support can lag.

## Test/build signals
Build signals include successful parsing only under GCC-compatible extensions and x86_64. Useful tests compile each macro with both register and immediate arguments, verify target enabling via pragma scoping, and assemble emitted `tcvtrow*` and `tilemovrow` instructions.
