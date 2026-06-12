# Research: sources/gcc/gcc/config/i386/i386-builtin-types.def

## Purpose
This file is the declarative source of truth for x86 builtin type signatures used by GCC. It enumerates primitive types, vector forms, pointer forms, function signatures, and semantic aliases that the AWK generator turns into compact registration tables.

## Important APIs/data structures
- Directive language:
  - `DEF_PRIMITIVE_TYPE`
  - `DEF_VECTOR_TYPE`
  - `DEF_POINTER_TYPE`
  - `DEF_FUNCTION_TYPE`
  - `DEF_FUNCTION_TYPE_ALIAS`
- Type families covering scalar integers/floats, MMX/SSE/AVX/AVX-512 vectors, pointers to those types, and thousands of builtin signature combinations.
- Alias suffixes such as `ROUND`, `PTEST`, `COUNT`, `CONVERT`, `CMP`, and `TF`, which let expanders distinguish semantic classes while reusing a base signature.

## Control flow
This file has no runtime logic; its structure is data-driven:
1. Define base scalar types and note ABI-sensitive choices in comments.
2. Define vector types by width and lane type.
3. Define pointer and const-pointer variants.
4. Enumerate builtin function signatures from simple zero-argument forms up through complex masked/rounded vector signatures.
5. Add aliases that annotate selected signatures for backend expander behavior.
6. Extend the catalog over time with newer ISA families such as GFNI, BF16, FP16, AVX10.2, KEYLOCKER, PREFETCHI, SM3/SM4, SHA512, and USER_MSR.

## Dependencies
- Consumed by `i386-builtin-types.awk`.
- The scalar and vector identifiers correspond to GCC internal tree nodes and machine modes referenced by the generator and builtin-registration code.

## Integration points
- Central integration point between public intrinsic headers, frontend builtin declarations, and backend expanders.
- Signature aliases directly inform expander logic that treats otherwise identical function types differently.

## Risks
- This file is large and manually curated; omissions or misordered identifiers can break specific intrinsics far from the changed area.
- Comments show some definitions intentionally preserve historical mangling rather than the most "logical" tree node choice.
- New ISA additions increase the chance of duplicate or inconsistent signature entries.

## Test/build signals
- A valid generator run is the first signal.
- Strong downstream signals include successful builtin registration, intrinsic header compilation, overload resolution tests, and codegen tests for newly added instruction families.
