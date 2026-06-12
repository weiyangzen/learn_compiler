# Research: sources/gcc/gcc/gimple-isel.cc

## Purpose
This file implements the `isel` GIMPLE pass, a pre-RTL instruction-selection preparation pass. It rewrites certain vector operations and atomic builtin idioms into internal functions or simpler patterns that map better to target optabs and backend expansion.

## Important APIs/data structures
- Pass class `pass_gimple_isel`.
- Vector lowering helpers:
  - `gimple_expand_vec_set_extract_expr`
  - `gimple_expand_vec_cond_expr`
- Comparison duplication helper:
  - `maybe_duplicate_comparison`
- Atomic idiom optimizers:
  - `convert_atomic_bit_not`
  - `optimize_atomic_bit_test_and`
  - `optimize_atomic_op_fetch_cmp_0`
  - `gimple_isel_builtin_call`
- Uses many internal functions such as `IFN_VEC_SET`, `IFN_VEC_EXTRACT`, `IFN_VCOND_MASK`, `IFN_BIT_ANDN`, `IFN_BIT_IORN`, and the `IFN_ATOMIC_*` families.

## Control flow
- `pass_gimple_isel::execute` walks every statement in every basic block and performs, in order:
  1. `targetm.instruction_selection (fun, &gsi)` so targets can rewrite first.
  2. `gimple_expand_vec_cond_expr`, replacing `VEC_COND_EXPR` with direct bitwise formulas or internal function calls.
  3. `gimple_expand_vec_set_extract_expr`, replacing `ARRAY_REF (VIEW_CONVERT_EXPR (vector))` patterns with `IFN_VEC_SET`/`IFN_VEC_EXTRACT`.
  4. If the current statement is a call, `gimple_isel_builtin_call` tries atomic idiom rewrites.
  5. If the current statement is a compare assignment, `maybe_duplicate_comparison` may clone it to improve tree-expression replacement around local `COND_EXPR` users.

Details of the major helpers:
- `gimple_expand_vec_set_extract_expr` recognizes scalar element accesses into non-addressable vector variables or hard registers, inserts SSA copies, rewrites to internal calls, and preserves/moves virtual operands.
- `gimple_expand_vec_cond_expr` lowers mask-based selects either into bitwise GIMPLE sequences or into `IFN_VCOND_MASK`, with several folds for common boolean-mask shapes like `c ? -1 : 0`.
- `gimple_isel_builtin_call` dispatches on builtin code and invokes the atomic optimizers.
- `optimize_atomic_bit_test_and` matches various `fetch_or/fetch_xor/fetch_and` plus mask-test idioms, converts them into dedicated atomic bit-test internal functions, optionally flips “after” semantics for xor-fetch, repairs debug uses, preserves throw/EH behavior, and removes obsolete statements.
- `optimize_atomic_op_fetch_cmp_0` matches `atomic_*_fetch` followed by comparison-to-zero and turns that into one boolean-returning internal function.

## Dependencies
- Depends on vector expansion support (`optabs-tree.h`, `optabs.h`, `internal-fn.h`, `expmed.h`) and folding helpers from [gimple-fold.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/gimple-fold.h).
- Uses CFG, EH, SSA, memory-model, and target hooks.
- Atomic transforms are gated by `flag_inline_atomics`, `optimize`, `optimize_debug`, and target optab availability.

## Integration points
- Registered by `make_pass_gimple_isel`.
- Requires `PROP_cfg`; returns `TODO_update_ssa`, and may additionally request CFG cleanup when rewrites change EH edges or control flow.
- The target hook `targetm.instruction_selection` is the first extension point and can preempt or complement the generic rewrites here.
- Downstream RTL expansion relies on the canonical internal functions emitted here.

## Risks
- This pass performs aggressive pattern matching over SSA use-def chains; missing one abnormal-PHI or debug-use case can break correctness.
- Several rewrites touch EH metadata and use `maybe_clean_or_replace_eh_stmt`, so exception behavior is a fragile boundary.
- Atomic idiom matching is broad and highly structural; small changes in canonical form can defeat optimization silently.
- Debug info maintenance is nontrivial, especially when rewrites collapse mask values to booleans or remove intermediate casts.
- The pass mutates statements while iterating, so iterator positioning bugs would be easy to introduce.

## Test/build signals
- Pass data requests `TODO_update_ssa`; `cfg_changed` triggers `TODO_cleanup_cfg`.
- The code contains many assertions about optab availability, operand structure, and mode compatibility, so internal checking builds should catch contract violations.
- Useful regression signals include dump-based or RTL-shape tests verifying:
  - `.VEC_SET` / `.VEC_EXTRACT` emission,
  - `IFN_VCOND_MASK` conversion,
  - atomic bit-test internal functions,
  - zero-compare fusion,
  - preserved EH/debug behavior.
