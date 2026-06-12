# Research: sources/gcc/gcc/config/i386/amxint8intrin.h

## Purpose
This header provides AMX-INT8 tile dot-product intrinsics for the four signed/unsigned operand combinations used by Intel AMX int8 matrix operations.

## Important APIs/data structures
The public macros are `_tile_dpbssd`, `_tile_dpbsud`, `_tile_dpbusd`, and `_tile_dpbuud`. They are all built from a shared `_tile_int8_dp_internal(name, dst, src1, src2)` inline-assembly template. The header also manages `amx-int8` target enabling with pragma push/pop.

## Control flow
The file rejects direct inclusion, conditionally enables the `amx-int8` feature, defines the x86_64 macros, and then restores target options. The shared macro reduces duplication by substituting the opcode name into the assembly template.

## Dependencies
Dependencies are the immintrin umbrella header, GNU inline-assembly support, x86_64 tile registers, and assembler support for the `tdpb*`/`tdpu*` instruction forms.

## Integration points
This header integrates with the rest of GCC’s AMX intrinsic family and with user code that manages AMX tiles directly. It lowers entirely through inline assembly, so assembler support is part of the integration surface.

## Risks
The macros are concise but type-light, so misuse of tile indices or unsupported targets may yield terse diagnostics. Because all four operations share a template, a single formatting bug would break the whole header.

## Test/build signals
Compile/assemble tests should cover all four opcode variants on x86_64, ideally with and without global `-mamx-int8` so the pragma path is exercised. Assembly output should show the expected `tdpbssd`, `tdpbsud`, `tdpbusd`, and `tdpbuud` mnemonics.
