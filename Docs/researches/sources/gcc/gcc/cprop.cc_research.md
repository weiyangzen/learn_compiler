# Research: sources/gcc/gcc/cprop.cc

## Purpose
`cprop.cc` implements GCC's RTL-level global constant and copy propagation pass. It builds dataflow facts for register-to-register copies and constant sets, applies both local and global propagation, discovers implicit sets exposed by conditional execution patterns, and tries to bypass conditional jumps when propagated information makes them reducible.

## Important APIs/data structures
- Core expression tracking:
  - `struct cprop_expr`: tracked assignment `DEST := SRC`, bitmap index, hash chaining, and per-basic-block available occurrences.
  - `struct cprop_occr`: last available occurrence of an expression in a basic block.
  - `struct hash_table_d`: bucketed hash table for tracked copy/constant expressions.
- Main global state:
  - `set_hash_table`
  - `implicit_sets`
  - `implicit_set_indexes`
  - `reg_set_bitmap`
  - propagation statistics counters
  - `cprop_obstack` for pass-scoped allocation
- Notable internal routines:
  - table building: `hash_scan_set`, `hash_scan_insn`, `compute_hash_table_work`, `compute_hash_table`
  - dataflow preparation: `compute_local_properties`, `compute_cprop_data`
  - rewriting: `try_replace_reg`, `constprop_register`, `cprop_insn`
  - local pass: `do_local_cprop`, `local_cprop_pass`
  - CFG-oriented optimization: `find_implicit_sets`, `bypass_block`, `bypass_conditional_jumps`
  - pass driver: `one_cprop_pass`, `execute_rtl_cprop`, `make_pass_rtl_cprop`
- Pass object: anonymous-namespace `pass_rtl_cprop`, derived from `rtl_opt_pass`.

## Control flow
The execution path is centered on `execute_rtl_cprop`:
1. Clean obvious unreachable blocks and run `df_analyze` with `DF_LR_RUN_DCE`.
2. Call `one_cprop_pass`.

Inside `one_cprop_pass` the workflow is staged:
1. Bail out if the function is trivial or if GCSE/CPROP heuristics say the pass is too expensive.
2. Run `local_cprop_pass` first; if it changes CFG reachability, delete unreachable blocks.
3. Run `find_implicit_sets`, which may split critical edges and expose pseudo-assignments worth propagating.
4. Re-run dataflow analysis if earlier stages changed anything.
5. Allocate `implicit_set_indexes`, build `set_hash_table`, and dump it if requested.
6. If the hash table is non-empty, allocate propagation bitmaps, compute global dataflow, and walk each block forward:
   - `cprop_insn` attempts substitutions.
   - `mark_oprs_set` invalidates facts after each instruction.
   - unconditional traps are normalized so later CFG cleanup stays valid.
7. Split after unconditional traps, then run `bypass_conditional_jumps` to rewrite jumps using propagated values and inserted edge copies.
8. Free pass-local structures, update dump statistics, and return whether changes occurred.
9. `execute_rtl_cprop` sets `flag_rerun_cse_after_global_opts` and runs `cleanup_cfg` when needed.

The control flow combines classic available-expression style dataflow with CFG surgery, so the pass is not just a simple substitution walker.

## Dependencies
- RTL and CFG infrastructure: `rtl.h`, `rtlanal.h`, `cfgrtl.h`, `cfganal.h`, `cfgcleanup.h`, `cfghooks.h`.
- Dataflow and optimization support: `df.h`, `gcse.h`, `lcm.h`, `cselib.h`, `dbgcnt.h`, `tree-pass.h`.
- Backend helpers: `emit-rtl.h`, `recog.h`, `insn-config.h`, `backend.h`.
- Diagnostics and dumps: `diagnostic-core.h`, `intl.h`, `toplev.h`.

## Integration points
- Registered into GCC's RTL pass pipeline through `make_pass_rtl_cprop`.
- Depends on preexisting DF facts and may request dead-code cleanup via `DF_LR_RUN_DCE`.
- Produces changes that can trigger rerunning later CSE (`flag_rerun_cse_after_global_opts`).
- Works on CFGs that must already be laid out (`PROP_cfglayout` is required).
- Explicitly avoids functions that call `setjmp`, enforced in the pass gate.

## Risks
- The file maintains its own solver/data structures rather than reusing a generic DF solver; comments note historical risks of infinite loops with unreachable blocks.
- Correctness depends on careful invalidation of register facts after each instruction and after CFG edits; stale DF or stale implicit-set metadata would miscompile.
- The pass intentionally distinguishes local and global opportunities, and comments indicate the split is partly historical; refactors can easily disturb profitability or convergence.
- Handling of `REG_EQUAL` notes, implicit sets, unconditional traps, and bypassed conditional jumps all represent specialized behavior that can silently affect code generation quality or legality.
- Memory management is manual and pass-scoped through obstacks and raw vectors, so lifecycle mistakes can corrupt later RTL passes.

## Test/build signals
- Build signal: this file is wired into the RTL pass manager and must type-check against a large slice of GCC backend APIs.
- Useful behavioral signals come from RTL optimization regressions, GCSE/copy-propagation tests, CFG cleanup tests, and target-specific codegen diffs showing constant folding or jump bypassing.
- Dump output (`-fdump-rtl-cprop` style workflows) is a primary debugging signal because the file emits hash-table dumps and propagation counts when `dump_file` is enabled.
