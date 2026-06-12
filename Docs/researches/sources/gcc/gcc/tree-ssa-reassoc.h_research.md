# Research: sources/gcc/gcc/tree-ssa-reassoc.h

## Purpose

`tree-ssa-reassoc.h` is a narrow companion header for the reassociation pass implementation. It does not declare the pass class itself; instead it exposes the small set of shared data structures and utility functions that other GCC code can use when interacting with reassociation-specific operand/range logic. The header mainly exists to make the pass's range-test normalization helpers and block-safety predicate available outside the `.cc` file.

## Important APIs And Data Structures

`operand_entry` is the pass's linearized operand record. Its fields encode:

- `rank`: the ordering priority assigned during reassociation.
- `id`: a stable tie-breaker used to keep sort results deterministic.
- `op`: the underlying `tree` operand.
- `count`: repeated-factor count, used notably by powi aggregation logic.
- `stmt_to_insert`: an optional deferred `gimple *` that must be materialized before the operand is consumed.

Even though the header exports the struct, the implementation in `tree-ssa-reassoc.cc` is what gives those fields meaning through ranking, vector sorting, and expression rebuilding.

`range_entry` is the reusable representation for a normalized range predicate. It stores:

- `exp`: the SSA expression being constrained.
- `low` and `high`: inclusive bounds, with `NULL_TREE` used for open-ended extremes.
- `in_p`: whether the range is the accepted range or its complement.
- `strict_overflow_p`: whether simplification depends on signed-overflow assumptions.
- `idx` and `next`: bookkeeping links used while sorting and merging candidate tests.

The declared helper APIs are:

- `dump_range_entry(FILE *, range_entry *)`
- `debug_range_entry(range_entry *)`
- `init_range_entry(range_entry *, tree exp, gimple *stmt)`
- `no_side_effect_bb(basic_block bb)`

## Control Flow

This header has no executable control flow by itself, but it defines the contracts consumed by the implementation:

- `init_range_entry` populates a `range_entry` from either an SSA boolean/integer expression or a `GIMPLE_COND`, normalizing comparison structure into a form that later optimizers can sort and merge.
- `dump_range_entry` and `debug_range_entry` provide debug-printing for those normalized ranges.
- `no_side_effect_bb` acts as a guard predicate for inter-basic-block rewrites. In the implementation, it rejects blocks with PHIs, trapping or side-effecting statements, non-SSA assignments, or values that escape the block.

The practical control-flow role of the header is therefore indirect: it exposes the analysis primitives that gate whether the reassociation pass can safely collapse multiple conditions into a single range or bit test.

## Dependencies

The types used in the structs and prototypes tie this header directly to GCC core IR types:

- `tree` for operands and range bounds.
- `gimple *` for statement-based analysis.
- `basic_block` for CFG safety checks.
- `FILE *` for dump output.

Because the header omits its own includes and relies on surrounding translation units to include the right GCC headers first, it is lightweight but not standalone. Any user of this header must already be in GCC middle-end code with tree/GIMPLE/CFG declarations visible.

## Integration Points

The implementation file includes this header and defines every declared helper. The most important integration points are:

- Range-test optimization code uses `range_entry` plus `init_range_entry` to canonicalize candidate comparisons before sorting and merging them.
- Debug paths use `dump_range_entry` and `debug_range_entry` to make those internal range states visible in dumps.
- Inter-basic-block optimization uses `no_side_effect_bb` to prove that a chain of condition blocks can be restructured without exposing side effects or letting SSA definitions escape.

Because the header exposes `operand_entry`, it also documents the shape of the pass's internal operand-vector elements for any GCC code that needs to inspect or construct reassociation worklists in the future.

## Risks

- `operand_entry` is shared as a plain struct with no invariants enforced in the type itself. Misinterpreting `rank`, `count`, or `stmt_to_insert` outside the implementation would be easy.
- `range_entry` uses sentinel conventions such as `NULL_TREE` bounds and the `in_p` flag rather than stronger tagged abstractions. Callers must preserve those conventions exactly.
- The header depends on include order. Using it without prior GCC IR declarations would fail at compile time.
- `no_side_effect_bb` looks simple at the interface level, but its implementation embodies strong assumptions about PHIs, trapping operations, and immediate uses. Callers that treat it as a generic "safe block" predicate could overextend it beyond its intended range-optimization context.

## Test/Build Signals

- This header should compile cleanly only in translation units that already include GCC's tree, GIMPLE, CFG, and stdio declarations; that include-order requirement is the main build signal.
- The debug helpers provide a straightforward runtime signal: if a caller can dump or debug-print a `range_entry`, the struct was at least initialized coherently enough to inspect.
- Since the declared functions are implemented entirely in `tree-ssa-reassoc.cc`, any signature drift between header and implementation would surface immediately as a compile or link failure.
- The small exported surface suggests validation is mostly indirect: successful reassociation/range-optimization tests in the implementation file are the practical proof that these declarations are still accurate and usable.
