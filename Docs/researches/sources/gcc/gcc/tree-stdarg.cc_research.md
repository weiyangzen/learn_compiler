# Research: sources/gcc/gcc/tree-stdarg.cc

## Purpose
This file implements GCC’s stdarg optimization and lowering pass. It has two jobs: lower `IFN_VA_ARG` internal calls into target-specific GIMPLE sequences, and when possible compute a reduced set of argument registers that must be saved for variadic functions by analyzing how `va_list` objects flow through the function.

## Important APIs/Data Structures
- `struct stdarg_info` from the companion header: tracks `va_list` variables, escape temporaries, current block, computed register save sizes, offsets, and the unique `va_start` context when available.
- `reachable_at_most_once()`: determines whether a `va_arg` site can execute no more often than its `va_start`.
- `va_list_counter_bump()`: symbolic backward walk that computes pointer/counter increments through SSA definitions.
- Simple-pointer helpers: `va_list_ptr_read`, `va_list_ptr_write`, `check_va_list_escapes`, `check_all_va_list_escapes`.
- Structured-`va_list` helpers: `va_list_counter_struct_op`, `va_list_counter_op`.
- `find_va_list_reference()`: tree walk callback used to detect raw references/escapes.
- Main optimizer `optimize_va_list_gpr_fpr_size()`.
- Lowering helpers `expand_ifn_va_arg_1()` and `expand_ifn_va_arg()`.
- Pass wrappers `pass_stdarg` and `pass_lower_vaarg`.

## Control Flow
`pass_stdarg::execute()` always calls `expand_ifn_va_arg()` first so `IFN_VA_ARG` is removed regardless of whether the function itself is variadic. `expand_ifn_va_arg_1()` scans all blocks for `IFN_VA_ARG` calls, reconstructs the `va_arg` expression by balancing the incoming `&ap`, asks `targetm.gimplify_va_arg_expr()` for the target-specific expansion, inserts the resulting pre/post sequences, removes the original internal call and its VDEF, then updates SSA and dominance info if any modifications occurred.

If `flag_stdarg_opt` is enabled and `fun->stdarg` is set, `optimize_va_list_gpr_fpr_size()` tries to shrink the amount of register-save area required on entry. It first locates all `__builtin_va_start` sites, rejects unsupported forms such as globals, non-local `va_list`s, multiple starts for simple pointer-based ABIs, or backends that do not expose GPR/FPR counter fields for structured `va_list`s. It then computes dominators and scans every PHI and statement looking for recognized `va_list` read/write patterns.

For simple pointer `va_list` ABIs, the pass tracks temporaries derived from the original `va_list`, proves monotonic pointer bumps with `va_list_counter_bump()`, and checks whether these temporaries escape. For structured `va_list` ABIs, it recognizes reads/writes of the backend-provided counter fields and updates `cfun->va_list_gpr_size` / `cfun->va_list_fpr_size` accordingly. If any unexpected use, unsupported flow pattern, or escape is seen, the pass falls back to saving the maximum register set. Otherwise it records exact or bounded sizes in the function object for backend use.

## Dependencies
- GIMPLE/SSA and CFG traversal from `gimple.h`, `ssa.h`, `gimple-iterator.h`, `tree-into-ssa.h`, and `tree-cfg.h`.
- Target ABI hooks from `target.h`, especially `targetm.fn_abi_va_list`, `targetm.gimplify_va_arg_expr`, and optional `targetm.stdarg_optimize_hook`.
- Expression lowering helpers from `gimplify.h` and `gimple-walk.h`.
- Front-end naming/dump support from `langhooks.h` and `gimple-pretty-print.h`.

## Integration Points
This pass sits between generic front-end lowering and target-dependent variadic calling convention support. It communicates with backends through `cfun->va_list_gpr_size`, `cfun->va_list_fpr_size`, and target hooks, and with the SSA pipeline through inserted GIMPLE sequences and `update_ssa()`. `pass_lower_vaarg` provides a fallback lowering stage when `PROP_gimple_lva` has not already been established.

## Risks
- The optimization relies on pattern matching over SSA definitions of `va_list` temporaries; unexpected canonical forms or target-specific lowering differences can force conservative fallback.
- Escape analysis is intentionally strict: any suspicious PHI, assignment, or call use marks the `va_list` as escaping, which protects correctness but can miss optimization.
- `expand_ifn_va_arg_1()` mutates CFG and SSA in-place; incorrect sequencing around inserted blocks or VDEF cleanup would leave invalid IR.
- The pass assumes backend-provided counter-field metadata is accurate for structured `va_list` ABIs.

## Test/Build Signals
The `stdarg` pass requires `PROP_cfg | PROP_ssa` and provides `PROP_gimple_lva`. Strong signals include successful elimination of all `IFN_VA_ARG` calls, correct `cfun->va_list_{gpr,fpr}_size` values in dump output, and conservative fallback to maximum save sizes when analysis sees escapes or unsupported patterns. Checking builds also assert that no `IFN_VA_ARG` remains after lowering.
