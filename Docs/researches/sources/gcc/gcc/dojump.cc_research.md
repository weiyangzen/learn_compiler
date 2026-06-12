# Research: sources/gcc/gcc/dojump.cc

## Purpose
`dojump.cc` lowers tree-level boolean and relational expressions into RTL compare-and-branch sequences. It is part of GCC's expression expansion pipeline, handling stack-adjust deferral, branch probability propagation, target compare capabilities, and fallback expansion for wide integer and floating-point cases.

## Important APIs/Data Structures
- Stack-adjust management: `init_pending_stack_adjust`, `discard_pending_stack_adjust`, `clear_pending_stack_adjust`, `do_pending_stack_adjust`, `save_pending_stack_adjust`, and `restore_pending_stack_adjust`.
- High-level jump entry points: `jumpif`, `jumpifnot`, `jumpif_1`, and `jumpifnot_1`.
- Core lowering helpers: `do_jump`, `do_jump_1`, `do_compare_rtx_and_jump`, `do_jump_by_parts_greater`, `do_jump_by_parts_equality`, and their `_rtx` helpers.
- Floating-comparison normalization uses `split_comparison`.
- Bit-test cost selection is handled by `prefer_and_bit_test`.

## Control Flow
- Front ends or expanders call `jumpif`/`jumpifnot`; these delegate to `do_jump`.
- `do_jump` pattern-matches the tree code. It folds constants, strips identity conversions, inverts `TRUTH_NOT_EXPR`, lowers `COND_EXPR` with explicit labels, short-circuits logical `AND`/`OR`, and otherwise forwards binary comparisons to `do_jump_1`.
- `do_jump_1` decides whether a comparison can use direct target compares, must be decomposed word-by-word, or should be forwarded to `do_compare_and_jump`.
- `do_compare_rtx_and_jump` is the RTL-level dispatcher. It canonicalizes comparison direction, swaps operands when profitable, simplifies constant relations, and either emits target compares, splits floating-point comparisons, or decomposes wide integer compares by words.
- The wide-integer helpers perform lexicographic word comparisons or multiword zero/equality tests when the target lacks a single compare instruction for the mode.
- Pending stack adjustment is flushed before real control transfers, so compare/jump sequences do not leave deferred argument pops in inconsistent states.

## Dependencies
- Deeply tied to RTL and tree expansion infrastructure: `rtl.h`, `tree.h`, `emit-rtl.h`, `expr.h`, `optabs.h`, `explow.h`, `fold-const.h`, and target hooks.
- Uses branch prediction objects such as `profile_probability`.
- Depends on machine capability queries such as `can_compare_p`, `have_insn_for`, `BRANCH_COST`, and NaN-signaling predicates.

## Integration Points
- Sits on the hot path from generic trees to machine RTL branches.
- Shares global state with expression expansion through `pending_stack_adjust`, `stack_pointer_delta`, and `inhibit_defer_pop`.
- Cooperates with target cost models and compare optabs to pick profitable compare forms.
- Tree and RTL layers meet here: tree expressions are partially interpreted before falling back to `expand_normal`.

## Risks
- Branch-probability handling is subtle, especially when logical expressions are split or comparison direction is reversed.
- Correctness depends on honoring target compare support and NaN semantics; mistakes in `split_comparison` or reversal logic can silently miscompile floating-point control flow.
- Multiword comparisons assume precise word extraction and endianness handling; these paths are easy to under-test on uncommon targets.
- Deferred stack adjustment interacts with control-flow emission and dead code removal, so state-restoration mistakes can corrupt stack accounting.

## Test/Build Signals
- No local selftests are defined in this file.
- Strong build signal comes from its centrality: it includes many backend headers and uses target macros and helpers that tend to break compilation when interfaces change.
- Numerous `gcc_assert`/`gcc_unreachable` checks protect unsupported tree shapes and impossible compare decompositions in checking builds.
