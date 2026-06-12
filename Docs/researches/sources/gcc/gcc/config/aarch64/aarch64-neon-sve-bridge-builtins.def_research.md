# Research: sources/gcc/gcc/config/aarch64/aarch64-neon-sve-bridge-builtins.def

## Purpose
This `.def` file declares the small set of NEON-SVE bridge builtins used to move or duplicate Neon quad-vector values through SVE-facing interfaces.

## Important APIs/data structures
- The file is driven by `DEF_NEON_SVE_FUNCTION(A, B, C, D, E)`.
- It declares three builtins: `svset_neonq`, `svget_neonq`, and `svdup_neonq`.
- The macro arguments encode both user-visible naming and backend metadata such as operation identifiers and type categories (`all_data`, `none`).

## Control flow
- There is no runtime code; consumers include this file with `DEF_NEON_SVE_FUNCTION` bound to a generator macro.
- If the includer forgets to define the macro, the local fallback definition expands to nothing, making the file inert.

## Dependencies
- Depends entirely on the include-site macro contract.
- The semantic meaning of `all_data` and the operation identifiers lives outside this file in the builtin-generation framework.

## Integration points
- Participates in GCC’s AArch64 builtin registration machinery for ACLE/SVE intrinsics.
- Bridges the fixed-width Neon and scalable-vector SVE worlds, which is relevant for frontend intrinsic exposure and backend code selection.

## Risks
- Because the file is declarative and macro-driven, mismatches between the expected macro signature and the include site can silently generate wrong builtin tables.
- The file is intentionally minimal; adding new bridge operations requires coordination with parser/generator code elsewhere, not just this list.

## Test/build signals
- Builtin `.def` files are typically exercised by compile tests for intrinsic availability and code generation, not by local unit tests.
- The guarded default macro pattern is a clear signal that this file is meant for repeated inclusion in table-generation contexts.
