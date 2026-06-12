# Research: sources/gcc/gcc/tree-ssa-copy.cc

## Purpose
This file implements GCC's SSA copy propagation pass and the supporting machinery that safely replaces SSA names with equivalent SSA names or constants while keeping SSA metadata coherent. It computes a copy lattice over SSA names, uses the generic SSA propagation engine to solve it, and then performs substitution and folding using the discovered copy-of relations.

## Important APIs and data structures
- `copy_prop`: subclass of `ssa_propagation_engine` with `visit_stmt` and `visit_phi` handlers.
- `prop_value_t` and global `copy_of[]`: per-SSA-version lattice state. `NULL` means undefined, `self` means varying/not a copy, and any other tree means the version is a copy of that value.
- `stmt_may_generate_copy`, `get_copy_of_val`, `set_copy_of_val`, `valueize_val`: core helpers for querying and updating the copy lattice.
- `copy_prop_visit_assignment` and `copy_prop_visit_cond_stmt`: evaluate assignments and conditionals during propagation.
- `copy_folder`: subclass of `substitute_and_fold_engine` used in the final rewrite phase.
- `execute_copy_prop`: pass-local driver.
- `make_pass_copy_prop`: pass factory exposing the `"copyprop"` GIMPLE pass.

## Control flow
`execute_copy_prop` initializes state with `init_copy_prop`, which allocates `copy_of[]`, scans every block, and marks only potentially productive statements and PHIs for revisiting by the propagation engine. Statements that cannot generate useful copies have their defs immediately marked as self-copies so the lattice starts in a stable "not a copy" state.

During propagation, `copy_prop::visit_stmt` handles SSA assignments and conditionals. Assignments are folded through `gimple_fold_stmt_to_constant_1` using `valueize_val`, then accepted only if the result is an SSA name or invariant and `may_propagate_copy` allows the replacement. Conditionals are folded to try to determine a unique outgoing edge, letting the propagation engine treat some CFG edges as executable/non-executable. `copy_prop::visit_phi` merges only executable incoming edges, rejects abnormal-PHI inputs and loop-closed-SSA exit propagation, and treats a PHI as a copy only when all relevant arguments agree on the same value.

After the fixpoint, `fini_copy_prop` duplicates SSA metadata where needed, then runs `copy_folder.substitute_and_fold()` to rewrite uses and fold affected statements. If rewriting changed the IL, loop-iteration estimates and scalar-evolution caches are invalidated. The pass returns `TODO_cleanup_cfg` when substitution changed control or data flow enough to require cleanup.

## Dependencies
- SSA propagation framework: `tree-ssa-propagate.h`, `ssa.h`.
- GIMPLE folding and substitution: `gimple-fold.h`, `fold-const.h`, `substitute_and_fold_engine`.
- CFG and loop analysis: `tree-cfg.h`, `cfgloop.h`, `tree-scalar-evolution.h`, `tree-ssa-loop-niter.h`.
- Copy-safety helpers such as `may_propagate_copy`, points-to/range duplication, and executable-edge tracking.

## Integration points
- Registered as the `"copyprop"` GIMPLE pass through `make_pass_copy_prop`.
- Uses the generic propagation engine rather than a custom worklist, so it participates in GCC's standard SSA executable-edge simulation.
- Final substitution goes through `substitute_and_fold_engine`, meaning downstream folding and CFG cleanup are triggered in the same style as other SSA simplification passes.
- The pass explicitly updates points-to and range information for copied SSA names to preserve analyses consumed later in the pipeline.

## Risks
- The lattice intentionally conflates "not yet visited" and "undefined until proven useful" states, so correctness depends on revisitation scheduling by the SSA propagation engine.
- PHI handling is conservative around abnormal edges and loop exits; missing one of these guards could create invalid cross-edge propagation.
- Replacements are gated by `may_propagate_copy`; weakening that contract would risk invalid EH-sensitive or extension-sensitive substitutions.
- The pass updates analysis caches only after final substitution, so any future mid-pass consumer of stale scalar-evolution data would be risky.

## Test/build signals
- Pass registration is explicit through `pass_data_copy_prop` with required `PROP_ssa | PROP_cfg`; successful build means the unit still fits GCC's pass interface.
- Detailed dump support exists throughout `visit_stmt`, `visit_phi`, and the copy-chain printer, which is the main debugging signal for regressions.
- Return of `TODO_cleanup_cfg` is the local build/runtime signal that substitutions changed the CFG enough to require later cleanup.
