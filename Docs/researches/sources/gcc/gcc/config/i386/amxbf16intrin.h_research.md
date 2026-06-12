# Research: sources/gcc/gcc/config/i386/amxbf16intrin.h

## Purpose
This header provides the AMX-BF16 tile dot-product intrinsic surface for GCC. It exposes a macro wrapper around the `tdpbf16ps` instruction.

## Important APIs/data structures
The main API is `_tile_dpbf16ps(dst, src1, src2)`, implemented through `_tile_dpbf16ps_internal`. The file conditionally enables `amx-bf16` with `#pragma GCC target("amx-bf16")` and restricts the macro definitions to `__x86_64__`.

## Control flow
After enforcing inclusion through `<immintrin.h>`, the header optionally pushes target options, defines the inline-assembly macro, and then restores prior options. There is no runtime branching; the control is purely compile-time.

## Dependencies
Dependencies are the immintrin umbrella header, x86_64 AMX tile register support, and assembler acceptance of the `tdpbf16ps` instruction.

## Integration points
The header integrates with AMX-enabled user code through `<immintrin.h>` and lowers directly through inline assembly rather than a builtin wrapper. It is one feature slice in the broader GCC AMX intrinsic family.

## Risks
The macro API takes tile register numbers rather than typed tile objects, so misuse is easy and diagnostics may be poor. As with the other AMX headers, correctness depends on tight agreement between compiler feature gating and assembler instruction support.

## Test/build signals
Expected signals are successful compile/assemble on x86_64 with and without global `-mamx-bf16`, relying on the header pragma when needed. Assembly inspection should show `tdpbf16ps`.
