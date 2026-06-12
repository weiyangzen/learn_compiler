# Research: sources/gcc/gcc/config/arm/arm_neon_builtins.def

## Purpose
This file is a declarative inventory of ARM NEON builtins. It does not implement code directly; instead it enumerates builtin families and supported type variants so other ARM backend code can generate declarations, metadata tables, and lowering logic from a single source of truth.

## Important APIs/data structures
- Macro invocations such as `VAR1` through `VAR14`, `BINOP`, `TERNOP`, `UNOP`, `GETLANE`, `SETLANE`, `LOAD1`, `STORE1`, `MAC_LANE`, `MAC_N`, `COMBINE`, `BSWAP`, and crypto-adjacent dot-product and BF16 forms.
- Encoded type suffixes such as `v8qi`, `v4hi`, `v2si`, `v2sf`, `v16qi`, `v8hf`, `v4sf`, `v2di`, `v4bf`, and `v8bf`, which describe the vector mode coverage for each builtin family.
- Builtin name groups covering arithmetic, saturating arithmetic, widening/narrowing moves, lane access, table lookup, load/store tuples, dot-product, complex arithmetic, BF16 conversion, and matrix multiply style operations.

## Control flow
There is no runtime control flow in this file. Control is entirely driven by repeated macro expansion:
- A consumer defines the `VAR*` and category macros before inclusion.
- Each line expands into target-specific builtin declarations or tables.
- The file’s ordering groups related builtins together, which matters for readability and may matter for generated enum/table stability in consuming code.

## Dependencies
- Depends on external macro definitions supplied by the includer.
- Assumes ARM vector mode names and builtin-generation conventions used by the ARM backend.
- Shares structure with `arm_vfp_builtins.def`; the VFP-only file explicitly says it generates the same kinds of structures.

## Integration points
- Feeds ARM builtin registration machinery elsewhere in the backend.
- Covers NEON intrinsics exposed to front ends through generated builtin declarations.
- Includes advanced extensions such as FP16, BF16, dot-product, complex multiply-accumulate, and tuple load/store forms, so it is a key source file for keeping the intrinsic surface synchronized with backend support.

## Risks
- Because the file is pure data, errors here are easy to miss until generation or compile time: wrong macro family, wrong mode list, missing variant, or inconsistent ordering can silently produce incomplete or mismatched builtin tables.
- The comment near `vget_lane` notes incomplete coverage, which is an explicit maintenance risk.
- Large macro-driven inventories make regressions likely when adding new architectural features without updating every expected variant.

## Test/build signals
- Successful backend compilation is the first signal that macro signatures and mode names remain valid.
- Front-end intrinsic tests for NEON availability and overload resolution are the practical validation path.
- Any consumer that generates enums or tables from this file is sensitive to entry ordering and completeness, so diffs in generated artifacts or builtin counts are useful review signals.
