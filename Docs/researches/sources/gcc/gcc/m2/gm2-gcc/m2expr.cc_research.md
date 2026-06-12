# Research: sources/gcc/gcc/m2/gm2-gcc/m2expr.cc

## Purpose
`m2expr.cc` is the main expression-construction engine for gm2. It builds GCC `tree` nodes for arithmetic, comparisons, set operations, shifting/rotation, addressing, indirection, component and array access, complex-number helpers, size queries, constant parsing, and optional runtime overflow checks for whole and floating values.

## Important APIs/data structures
- Core builders include `m2expr_build_unary_op`, `m2expr_build_binary_op`, and their `_check` variants, which wrap raw GCC tree construction with gm2-specific folding, pointer arithmetic handling, and optional range checks.
- Arithmetic families:
  - `BuildAdd/Sub/Mult`
  - `BuildDivTrunc/Ceil/Floor/RDiv`
  - `BuildModTrunc/Ceil/Floor`
  - `BuildDivM2` / `BuildModM2` dialect-dependent selectors
  - checked variants for each.
- Bit/set families:
  - `BuildLSL`, `BuildLSR`, `BuildLRL`, `BuildLRR`
  - `BuildLogicalShift`, `BuildLogicalRotate`
  - `BuildLogicalAnd`, `BuildLogicalOr`, `BuildLogicalDifference`, `BuildSymmetricDifference`
  - `BuildIfInSet`, `BuildIfNotInSet`, `BuildSetNegate`.
- Aggregate/address families:
  - `BuildAddr`, `BuildIndirect`, `BuildComponentRef`, `BuildArray`, `BuildOffset`, `BuildOffset1`, `GetRValue`.
- Constant and type helpers:
  - `CSTIntToString`, `StrToWideInt`, `OverflowZType`
  - `FoldAndStrip`, `TreeOverflow`, `RemoveOverflow`
  - `GetSizeOf`, `GetSizeOfInBits`, `BuildTBitSize`, `BuildSystemTBitSize`
  - canonical zero/one constructors for INTEGER/CARDINAL/WORD/POINTER/BITSET.
- Stateful data:
  - `label_count` for synthesized shift/rotate control-flow labels.
  - `set_full_complement`, initialized by `m2expr_init`, used for set negation.

## Control flow
- Most public builders follow a common pipeline: assert source location, fold/strip operands, normalize special types such as ADDRESS, build a GCC node, then fold again.
- Checked arithmetic routes through `m2expr_build_binary_op_check` or `m2expr_build_unary_op_check`, which:
  1. detect pointer-plus/pointer-minus cases,
  2. optionally prepend whole-value overflow checks via `M2Range_BuildIfCallWholeHandlerLoc`,
  3. build the actual expression,
  4. optionally append floating overflow checks via `m2expr_checkRealOverflow`.
- Division and modulus semantics are dialect-sensitive. `BuildDivM2` and `BuildModM2` switch between truncating GCC operators and ISO/PIM4-style floor-or-ceil behavior depending on `M2Options_GetISO`, `M2Options_GetPIM4`, and `M2Options_GetPositiveModFloor`.
- Shift and rotate statement builders (`BuildLogicalShift`, `BuildLogicalRotate`) generate explicit branch-and-label control flow when the shift/rotate count is not a compile-time constant, using `m2statement_*` helpers and unique synthetic labels.
- Range/overflow checking is implemented as large hand-built boolean trees for add/subtract/multiply/divide/modulus cases, encoded directly as compositional GCC expressions rather than table-driven logic.
- Constant parsing is split: `OverflowZType` does a fast width estimate, `ToWideInt` performs digit-by-digit base-specific parsing, and `StrToWideInt` combines the two.

## Dependencies
- Broad dependency surface:
  - `m2convert` for type normalization and scalar conversions.
  - `m2decl` for integer constants and target bit-width information.
  - `m2options` for dialect and runtime-check flags.
  - `m2range` for whole/real runtime handler call generation.
  - `m2statement` for emitted assignments, gotos, labels, and conditional jumps.
  - `m2type`, `m2tree`, `m2treelib`, `m2builtins`, `m2linemap`, `m2assert`.
- GCC internals from `gcc-consolidation.h`, including tree codes, folding, pointer arithmetic nodes, and `widest_int`.
- Generated GTY support via `gt-m2-m2expr.h`.

## Integration points
- This file is the expression backend used by the rest of gm2; conversion, declaration, range-checking, and statement builders all feed into or depend on it.
- Runtime behavior changes significantly with `M2Options` flags, so it is the point where dialect options become concrete tree semantics.
- `m2expr_init` must run to precompute the all-ones set complement mask used by set negation.

## Risks
- The file is very large and mixes low-level tree construction with semantic policy, making it hard to reason about in isolation.
- Overflow checking logic is hand-expanded into many boolean subexpressions; subtle sign or boundary bugs are plausible and difficult to audit.
- There is a suspicious condition in `m2expr_build_binary_op_check`: `if ((code != LSHIFT_EXPR) && (code != RSHIFT_EXPR) && (code != LROTATE_EXPR) && (code == RROTATE_EXPR))`. As written, the final conjunct makes the whole condition true only for `RROTATE_EXPR`, which is likely not what the preceding exclusions intended.
- Several helpers emit statements as side effects during expression construction (`m2expr_checkRealOverflow`, logical shift/rotate builders), so callers must understand whether they are requesting pure expressions or statement-generating helpers.
- Behavior for ISO division/modulus depends on option flags rather than explicit caller choice, so semantic drift can occur if option handling changes.

## Test/build signals
- No file-local tests exist.
- Build signals are strong: this unit touches generated GTY support, GCC tree codes, builtin functions, front-end statement emission, and runtime range-check integration.
- Regression coverage should focus on:
  - checked overflow behavior around subrange edges,
  - ISO/PIM4 vs truncating division/modulus semantics,
  - pointer arithmetic and address conversions,
  - set rotate/shift correctness,
  - constant-literal parsing near `WIDE_INT_MAX_PRECISION`.
