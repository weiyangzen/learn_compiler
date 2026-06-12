# Research: sources/gcc/gcc/tree-ssa-loop.cc

## Purpose
This file is the coordinator for tree-SSA loop optimization infrastructure. It defines pass shells for entering, grouping, and finalizing the loop pipeline, and it implements a few shared utilities used by other loop passes.

## Important APIs/data structures
The main exported surface is the set of pass factories:
- `make_pass_fix_loops`
- `make_pass_tree_loop`
- `make_pass_oacc_kernels`
- `make_pass_ipa_oacc`
- `make_pass_ipa_oacc_kernels`
- `make_pass_tree_no_loop`
- `make_pass_tree_loop_init`
- `make_pass_scev_cprop`
- `make_pass_iv_optimize`
- `make_pass_tree_loop_done`

Shared utilities implemented here are:
- `for_each_index`: recursive memory-reference walker that finds SSA/index-bearing operands across `MEM_REF`, `ARRAY_REF`, `COMPONENT_REF`, `TARGET_MEM_REF`, and related nodes.
- `get_lsm_tmp_name`: bounded temporary-name synthesizer for loop store-motion style rewrites.
- `tree_num_loop_insns`: loop-size estimator over all statements in the loop body.

The pass classes are thin `gimple_opt_pass` or `simple_ipa_opt_pass` wrappers around GCC pass manager metadata and an `execute` or `gate` method.

## Control flow
The file organizes the loop pipeline in phases:
- `pass_fix_loops` repairs loop structure when `LOOPS_NEED_FIXUP` is set, after recomputing dominators.
- `pass_tree_loop` and `pass_tree_no_loop` are grouping passes gated by whether loop optimization is enabled and whether the function actually has loops.
- `pass_tree_loop_init` initializes loop optimizer state, records exits, rewrites into loop-closed SSA, and initializes scalar evolution.
- `pass_scev_cprop` enables Ranger, performs final-value replacement from innermost loops outward, then returns CFG/SSA cleanup flags if anything changed.
- `pass_iv_optimize` runs `tree_ssa_iv_optimize` when there is real loop structure to optimize.
- `pass_tree_loop_done` tears loop state down by freeing iteration estimates, finalizing SCEV, and finalizing loop optimizer data.

The utility routines are used by other passes rather than by a local top-level driver. `for_each_index` is the most control-flow-heavy helper: it performs a tree walk with per-node callback dispatch and stops early if the callback returns false.

## Dependencies
This file sits at the center of the loop optimizer stack and depends on:
- pass manager infrastructure from `tree-pass.h`
- loop manipulation and analysis from `cfgloop.h`, `tree-ssa-loop-manip.h`, `tree-ssa-loop-niter.h`, and `tree-scalar-evolution.h`
- IV optimization from `tree-ssa-loop-ivopts.h`
- OpenACC-related gating from `omp-general.h` and attribute lookup helpers
- dominance, SSA, and generic GIMPLE/tree helpers

## Integration points
This file is how the wider GCC pass pipeline enters and exits tree loop optimization. The pass factories are referenced by pass scheduling code elsewhere. The helper APIs are consumed by loop passes such as prefetching and store motion, while initialization/finalization establish the invariants those passes expect: discovered loops, loop-closed SSA, recorded exits, and active scalar-evolution state.

## Risks
The main risk is invariant management. Several passes assume that after `loopinit`, loop state satisfies normalized form, exit recording, and SCEV availability. If this sequencing changes, downstream passes can silently misbehave. `for_each_index` is also a correctness-sensitive utility: unsupported tree shapes hit `gcc_unreachable`, so callers rely on the GIMPLE form being constrained. `get_lsm_tmp_name` intentionally truncates names to a fixed length, which is acceptable for readability but means it is not a uniqueness mechanism by itself.

## Test/build signals
Build signals are explicit in pass metadata and `todo` flags: `loopinit` requests address-taken updates, `scev_cprop` may request CFG cleanup and virtual SSA refresh, `ivopts` finishes with SSA update, and `loopdone` provides `PROP_loop_opts_done` plus CFG cleanup. Runtime safety is guarded with assertions such as loop-state checks and `gcc_unreachable` in unsupported tree cases. Regressions here usually surface as loop-pipeline failures across many loop transforms rather than in one isolated optimization.
