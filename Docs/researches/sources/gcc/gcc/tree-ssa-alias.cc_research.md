# Research: sources/gcc/gcc/tree-ssa-alias.cc

## Purpose
`tree-ssa-alias.cc` implements GCC's tree/GIMPLE alias oracle for SSA form. Its job is to answer whether two memory references may alias, whether a statement may clobber or use a reference, whether dereferencing a pointer may reach global memory, and how to walk virtual-use/virtual-def chains while filtering out non-aliasing memory traffic. It is the execution-side implementation behind the declarations in `tree-ssa-alias.h`.

## Important APIs and Data Structures
- `alias_stats`: per-query counters for major alias-oracle paths, component-reference disambiguators, statement-kill checks, and IPA mod/ref usage.
- `ao_ref`: cached decomposition of a memory reference into `base`, `offset`, `size`, `max_size`, alias sets, and volatility. The implementation fills and queries this object through:
  - `ao_ref_init`
  - `ao_ref_init_from_ptr_and_size`
  - `ao_ref_init_from_ptr_and_range`
  - `ao_ref_base`
  - `ao_ref_alias_set`
  - `ao_ref_base_alias_set`
  - `ao_ref_alias_ptr_type`
  - `ao_ref_base_alias_ptr_type`
- Pointer/points-to predicates:
  - `ptr_deref_may_alias_global_p`
  - `ptr_deref_may_alias_decl_p`
  - `ptr_derefs_may_alias_p`
  - `ptrs_compare_unequal`
- Reference/global predicates:
  - `ref_may_alias_global_p`
  - `stmt_may_clobber_global_p`
- Main alias queries:
  - `refs_may_alias_p_1`
  - `refs_may_alias_p`
  - `refs_anti_dependent_p`
  - `refs_output_dependent_p`
- Statement/call memory queries:
  - `ref_maybe_used_by_stmt_p`
  - `ref_maybe_used_by_call_p_1`
  - `call_may_clobber_ref_p_1`
  - `stmt_may_clobber_ref_p_1`
  - `stmt_kills_ref_p`
- Virtual SSA walkers:
  - `walk_non_aliased_vuses`
  - `walk_aliased_vdefs`
  - `get_continuation_for_phi`
- Comparison/hashing support for alias-object caching:
  - `ao_compare::compare_ao_refs`
  - `ao_compare::hash_ao_ref`

## Control Flow
The file starts by normalizing memory references into `ao_ref`, then routing alias questions through progressively more specialized oracles.

For direct alias checks, `refs_may_alias_p_2` is the core dispatcher. It decomposes both references, rejects obvious non-memory bases, handles volatile accesses conservatively, strips `WITH_SIZE_EXPR`, and then dispatches by base kind:
- decl vs decl: `decl_refs_may_alias_p`
- decl vs indirect: `indirect_ref_may_alias_decl_p`
- indirect vs indirect: `indirect_refs_may_alias_p`

Inside those paths, the implementation layers multiple filters:
- simple base and range separation
- restrict-clique checks on `MEM_REF` / `TARGET_MEM_REF`
- points-to set queries via `SSA_NAME_PTR_INFO`
- TBAA alias-set conflict checks when `flag_strict_aliasing` and the caller allows TBAA
- access-path comparison for `COMPONENT_REF` / `ARRAY_REF` structures

The component-reference logic is a major subsystem:
- `same_type_for_tbaa`, `compare_type_sizes`, and `type_has_components_p` decide how far TBAA can reason structurally.
- `aliasing_component_refs_p` and `aliasing_component_refs_walk` try to find matching types in nested access paths and then refine with offsets.
- `nonoverlapping_refs_since_match_p`, `nonoverlapping_component_refs_p_1`, `nonoverlapping_component_refs_p`, and `nonoverlapping_array_refs_p` attempt non-overlap proofs that do not require full must-alias equivalence.

Call-side queries use two additional data sources before falling back to conservative answers:
- function-spec attributes through `check_fnspec`
- IPA mod/ref summaries through `modref_may_conflict`

The virtual SSA walkers are structured around those predicates. `walk_non_aliased_vuses` follows `VUSE` chains until a clobber is found, using optional translation/valueization callbacks to continue across partially understood states. `walk_aliased_vdefs` does the opposite: it walks backward over `VDEF` chains and PHIs, invoking the callback only for defs that may actually clobber the queried reference.

## Dependencies
- Tree/GIMPLE/SSA infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `tree-dfa.h`, `tree-eh.h`.
- Alias and TBAA utilities: `alias.h`, `tree-ssa-alias-compare.h`.
- Points-to analysis results declared in `tree-ssa-alias.h` and computed by `tree-ssa-structalias.cc`.
- IPA summaries and call-side memory modeling: `ipa-modref.h`, `ipa-modref-tree.h`, `ipa-reference.h`, `ipa-utils.h`, `cgraph.h`.
- Call contract metadata: `attr-fnspec.h`, internal/builtin function handling from `internal-fn.h` and `builtins.h`.
- Diagnostics/debugging: `dumpfile.h`, `gimple-pretty-print.h`, `print-tree.h`, `errors.h`, `dbgcnt.h`, `timevar.h`.

## Integration Points
- This file is the implementation target for most declarations in `tree-ssa-alias.h`.
- Passes that need memory disambiguation call `refs_may_alias_p`, `stmt_may_clobber_ref_p`, `ref_maybe_used_by_stmt_p`, or the virtual-operand walkers rather than reconstructing alias logic themselves.
- IPA mod/ref summaries are consulted opportunistically, so precision depends on earlier interprocedural analysis.
- `ao_compare` support is intended for caching/serialization-sensitive comparisons of memory references, including an LTO-safe mode.
- The use of `gimple_call_use_set`, `gimple_call_clobber_set`, and pointer info ties the oracle to the state of SSA and points-to rebuilding.

## Risks
- Precision is intentionally conservative when points-to info is missing, alias sets are zero, view conversions are involved, code pointers are encountered, or TBAA is disabled. That protects correctness but can sharply reduce optimization quality.
- Several comments mark known weak spots: missing TBAA pruning of points-to sets, imperfect handling of function/label declarations in points-to, view-converted accesses, flexible arrays, bitfields, and language-specific type-punning cases.
- Results depend on `flag_strict_aliasing`, `flag_delete_null_pointer_checks`, and IPA summary availability, so behavior changes across optimization modes.
- The walker APIs accept caller-provided callbacks that may translate references mid-walk; misuse there can invalidate assumptions about disambiguation monotonicity.
- Mod/ref testing is capped by `param_modref_max_tests`, so the implementation can deliberately give up and return "may alias" under cost pressure.

## Test/Build Signals
- The file contains extensive debug/dump entry points: `dump_alias_info`, `debug_alias_info`, `dump_points_to_solution`, `dump_alias_stats`, `debug_points_to_info_for`.
- `timevar_push/pop (TV_ALIAS_STMT_WALK)` brackets the virtual-operand walkers, signaling that compile-time cost here is tracked explicitly.
- Multiple comments reference specific regression sensitivities such as `gcc.dg/torture/alias-2.c`, PR71062, PR92152, and LTO-streaming behavior, indicating historically fragile areas.
- Internal assertions (`gcc_checking_assert`, `gcc_unreachable`, `internal_error`) are used heavily around structural invariants, so checking builds are expected to exercise this file aggressively.
