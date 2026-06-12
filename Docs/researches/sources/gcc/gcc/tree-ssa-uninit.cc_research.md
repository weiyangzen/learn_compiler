# Research: sources/gcc/gcc/tree-ssa-uninit.cc

## Purpose
This file implements GCC’s SSA-based uninitialized-value diagnostics. It supports both early definite-use warnings and later predicate-aware maybe-uninitialized warnings, using CFG reachability, PHI analysis, alias/VDEF walks, and predicate reconstruction to reduce false positives while still finding real undefined reads.

## Important APIs/Data Structures
- `possibly_undefined_names`: `hash_set<tree>` of SSA names whose values become possibly undefined through PHI propagation.
- `defined_args`: `hash_map<gphi *, uninit_analysis::func_t::phi_arg_set_t>` masking PHI operands proven defined under guarding predicates.
- `warn_uninit()`: central emission routine for `-Wuninitialized` and `-Wmaybe-uninitialized`, including `.DEFERRED_INIT` special cases.
- `check_defs()` and `walk_aliased_vdefs(...)`: inspect memory-def chains to decide whether an object read is killed before entry or may remain uninitialized.
- `struct wlimits`: budgets alias-walk cost and tracks whether the current statement is always executed and whether maybe-uninit warnings are enabled.
- `maybe_warn_operand()` / `maybe_warn_pass_by_reference()`: diagnose direct memory reads and by-reference argument reads.
- `compute_uninit_opnds_pos()`, `find_uninit_use()`, `warn_uninitialized_phi()`: late PHI-based analysis pipeline.
- `struct uninit_undef_val_t : uninit_analysis::func_t`: adapter exposing interesting PHI operands to predicate analysis.
- `pass_early_warn_uninitialized` and `pass_late_warn_uninitialized`: two pass entry points.

## Control Flow
The file has two complementary warning paths. `execute_early_warn_uninitialized()` computes dominators and post-dominators, optionally runs cheap VN for edge executability when not optimizing, then calls `warn_uninitialized_vars()`. That routine marks “always executed” blocks along executable fallthrough/post-dominator chains, warns on unconditional PHI fallthrough uses via `warn_uninit_phi_uses()`, scans SSA uses in each statement, and also inspects memory loads and by-reference calls through `maybe_warn_operand()` and `maybe_warn_pass_by_reference()`.

For memory reads, `maybe_warn_operand()` filters out suppressed warnings, zero-sized/out-of-bounds accesses, bit-insert pseudo-uses, globals, and empty types. It then walks aliased VDEFs with `check_defs()` to see whether the read can reach function entry without a killing clobber. If so, it derives a better diagnostic subject by chasing SSA definitions back to allocas, malloc, decls, or special constructor parameters and emits either certain or maybe warnings depending on `wlimits`.

The late pass, `execute_late_warn_uninitialized()`, is more predicate-aware. It recomputes dominators/post-dominators, marks all edges executable, records backedges and reverse-postorder, reruns the plain variable scan, then allocates `possibly_undefined_names` and `defined_args`. It visits PHIs in RPO order, computes which operands are uninitialized with `compute_uninit_opnds_pos()`, and calls `warn_uninitialized_phi()`. That routine uses `find_uninit_use()`, which asks `uninit_analysis` whether each PHI or statement use is guarded by a predicate strong enough to exclude the uninitialized incoming edge. Guarded PHI uses are memoized in `defined_args`; the first unguarded use triggers the warning.

## Dependencies
- SSA/GIMPLE/CFG infrastructure from `tree-ssa.h`, `tree-cfg.h`, `cfghooks.h`, and `gimple-iterator.h`.
- Predicate reconstruction from `gimple-predicate-analysis.h`.
- Range and executability information from `gimple-range.h` and `tree-ssa-sccvn.h`.
- Diagnostics and warning suppression from `diagnostic-core.h` and generic warning APIs.
- Call/attribute inspection from `attribs.h`, `builtins.h`, and `calls.h`.
- Dominator and CFG analysis from `domwalk.h` and `cfganal.h`.

## Integration Points
These passes are consumers of SSA form and CFG metadata rather than transformers of program semantics. They integrate with warning flags, internal functions such as `IFN_DEFERRED_INIT` and sanitizer intrinsics, attribute-driven access contracts, and the predicate-analysis engine. The late pass is designed to run after optimization so dead paths, jump threading, and simplified predicates improve warning precision.

## Risks
- Diagnostic precision depends heavily on conservative special cases; missing one `.DEFERRED_INIT`, sanitizer, or attribute pattern could create noise or hide a real issue.
- Alias-walk cost can become large; `wlimits` budgets reduce worst cases, but tighter budgets also lose proofs and suppress warnings.
- Predicate reasoning around loops/backedges is intentionally conservative, so some true positives may be dropped to avoid unsound path assumptions.
- The pass suppresses repeated warnings on declarations or statements; that avoids spam but can hide multiple distinct read sites in a single function.

## Test/Build Signals
Both passes require `PROP_ssa`. The early pass runs even without optimization; the late pass is gated by `warn_uninitialized || warn_maybe_uninitialized`. Good signals include stable diagnostics for definite uses, fewer false positives after optimization, correct handling of `.DEFERRED_INIT` and access attributes, and no SSA verification or dominance failures after predicate-driven scans.
