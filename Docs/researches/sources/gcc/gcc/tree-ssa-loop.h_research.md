# Research: sources/gcc/gcc/tree-ssa-loop.h

## Purpose
This header is the small shared contract for GCC tree-SSA loop optimizers. It defines the common induction-variable and loop-iteration descriptor types that analysis and transformation passes exchange, and it declares a few utility helpers implemented in `tree-ssa-loop.cc`.

## Important APIs/data structures
`affine_iv` models a simple induction variable as `base + step * i` plus a `no_overflow` bit. Passes such as loop splitting and unrolling depend on that overflow flag before rewriting exits or guards.

`tree_niter_desc` is the main loop-trip descriptor. It carries:
- `assumptions`: conditions under which the rest of the descriptor is valid.
- `may_be_zero`: whether the loop may exit before the latch executes once.
- `niter` and `max`: symbolic and bounded iteration counts.
- `control`, `bound`, and `cmp`: a normalized exit-condition shape used by transforms that need a predictable comparison form.

The declared helper APIs are:
- `for_each_index`: walks index-like subexpressions inside memory references.
- `get_lsm_tmp_name`: builds a temporary-name stem for loop store-motion style rewrites.
- `tree_num_loop_insns`: estimates loop size using caller-provided weights.
- `loop_containing_stmt`: inline helper that maps a `gimple *` to its containing loop through the statement basic block.

## Control flow
There is almost no executable logic here beyond `loop_containing_stmt`. The control flow is instead contractual: passes populate `affine_iv` and `tree_niter_desc`, then downstream transforms inspect fields like `no_overflow`, `cmp`, and `may_be_zero` to decide whether a rewrite is legal.

## Dependencies
The header assumes GCC core IR types such as `tree`, `gimple`, `basic_block`, `loop`, and `widest_int` are already available from surrounding includes. It also depends on loop CFG ownership via `bb->loop_father`.

## Integration points
This header is included by loop passes such as prefetching, splitting, unswitching, scalar-evolution consumers, and IV optimizers. It is the shared boundary between loop-analysis code that computes trip information and loop-transformation code that consumes it.

## Risks
The descriptor fields are intentionally conditional. Any pass that ignores `assumptions`, `may_be_zero`, or `no_overflow` can derive unsound bounds or emit incorrect rewritten exits. The `cmp` contract is also intentionally narrow; if a pass assumes broader comparison support than the documented normalized forms, it can mis-handle loops that are not safely unrollable or splittable.

## Test/build signals
This file is a low-level interface header, so its main build signal is compile-time coupling: changes here fan out to many loop passes. The declarations line up with implementations in `tree-ssa-loop.cc`, and the inline helper is simple enough that regressions are more likely to show up as pass miscompiles than as standalone build failures.
