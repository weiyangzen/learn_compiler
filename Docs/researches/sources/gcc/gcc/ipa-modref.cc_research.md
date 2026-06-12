# Research: sources/gcc/gcc/ipa-modref.cc

## Purpose

`ipa-modref.cc` implements GCC's mod/ref analysis for both local tree passes and interprocedural propagation. Its job is to summarize which memory locations a function may load from or store to, what parameter escape behavior is known through EAF flags, and whether the function has side effects, writes `errno`, or behaves nondeterministically. Those summaries are then consumed by alias analysis, DSE/CSE-style reasoning, pure/const inference, and later IPA transforms.

The file combines three related responsibilities:

- Local statement analysis over GIMPLE to build per-function summaries.
- IPA propagation over the call graph, including SCC iteration for recursion.
- LTO serialization/deserialization of summaries, including an alternate type-based encoding suitable for streaming.

## Important APIs/Data Structures

### Summary containers

- `modref_summary` is the main in-memory summary used during optimization. It owns:
  - `loads` and `stores` as `modref_records *`.
  - `kills` for store-kill information.
  - `arg_flags`, `retslot_flags`, and `static_chain_flags` for EAF escape/read/clobber/return facts.
  - flags such as `writes_errno`, `side_effects`, `nondeterministic`, `calls_interposable`.
  - post-processing fields `load_accesses`, `global_memory_read`, `global_memory_written`, `try_dse`.
- `modref_summary_lto` mirrors the same logical payload but stores mod/ref trees in a streamable form (`modref_records_lto`) using types instead of alias-set ids.
- `modref_summaries` and `modref_summaries_lto` are `fast_function_summary` specializations that manage per-`cgraph_node` summary lifetime and duplication.
- `fnspec_summary` and `escape_summary` are per-call-edge summaries. The former stores the resolved `fnspec` string for a call site; the latter stores parameter escape mappings (`escape_entry`).

### Analysis engines

- `modref_access_analysis` performs statement-level collection of loads, stores, global-memory accesses, call side effects, and recursive-call bookkeeping. It is the core local collector.
- `modref_eaf_analysis` performs SSA-based escape/argument-flag analysis using a custom lattice (`modref_lattice`) and on-demand DFS plus iterative propagation when cycles are found.
- `modref_lattice` tracks the current EAF flag set, escape points, and propagation edges for one SSA name version.

### Exported helpers implemented here

- `get_modref_function_summary (cgraph_node *)`
- `get_modref_function_summary (gcall *, bool *interposed)`
- `ipa_merge_modref_summary_after_inlining`
- `ipa_modref_cc_finalize`
- `ipa_modref_callee_reads_no_memory_p`

### Pass objects

- `pass_modref` is the local gimple pass entry point.
- `pass_ipa_modref` is the IPA pass that propagates summaries over the call graph and handles summary I/O hooks for LTO.

## Control Flow

### 1. Local summary construction

`pass_modref::execute` calls `analyze_function(false)`, which builds a `modref_access_analysis` and a `modref_eaf_analysis` for the current function body. The access analysis walks statements, records loads/stores into the summary trees, merges call effects where possible, and collapses to unknown/global forms when precision runs out. The EAF analysis starts from relevant SSA names such as parameters, return slot, and static chain, then derives direct and indirect escape/read/clobber/return properties.

At the end of local collection, `modref_summary::finalize` computes coarse summary facts:

- whether global memory may be read/written,
- whether the store set is precise enough to attempt DSE,
- the load-access count used by later heuristics.

### 2. Call handling during local analysis

Call processing mixes several information sources:

- direct callee summaries when already available,
- `fnspec` strings for builtins and attribute-based behavior,
- call flags (`ECF_CONST`, `ECF_PURE`, `ECF_NORETURN`, etc.),
- special reasoning about interposable callees and recursive calls.

If the call is too opaque, helper paths such as `record_unknown_load`, `record_unknown_store`, `record_global_memory_load`, and `record_global_memory_store` degrade precision by collapsing summary trees.

### 3. IPA propagation over SCCs

`pass_ipa_modref::execute` converts `summaries` into `optimization_summaries`, computes reduced postorder SCCs with `ipa_reduced_postorder`, then for each component runs:

- `modref_propagate_in_scc` for load/store/side-effect/nondeterminism propagation.
- `modref_propagate_flags_in_scc` for EAF/escape propagation.
- `finalize` again on the propagated summaries.

Propagation is iterative because recursive components require a fixed point. Unknown or interposable callees trigger conservative collapsing. Known callees merge their `loads` and `stores` through parameter remapping computed by `compute_parm_map`. If enough evidence accumulates, the pass also upgrades functions to pure/const with `ipa_make_function_pure` / `ipa_make_function_const`.

### 4. Inlining and signature-change repair

`ipa_merge_modref_summary_after_inlining` merges a callee summary into the transitive caller summary immediately after inlining, respecting effective caller/callee `ECF_*` semantics along the inline chain. It also remaps escape summaries and removes dead edge summaries.

`update_signature` repairs summaries after IPA cloning/signature changes by remapping parameter indices in `loads`, `stores`, `kills`, and `arg_flags` according to `clone_info::param_adjustments`. This is the bridge to `ipa-param-manipulation`.

### 5. LTO streaming

The IPA pass registers both writer and reader hooks:

- `modref_write` serializes useful summaries, argument flags, load/store trees, kills, and per-edge `fnspec` / escape summaries.
- `modref_read` and `read_section` rebuild local and/or LTO summaries depending on WPA/LTRANS mode.
- `write_modref_records` / `read_modref_records` handle the tree payload itself.

The file explicitly distinguishes normal mode from LTO mode because alias sets are not stable across streaming; LTO therefore stores types and reconstructs alias information later.

## Dependencies

This file depends heavily on GCC middle-end infrastructure rather than standalone utilities.

- Call graph and IPA frameworks: `cgraph.h`, `ipa-utils.h`, `symbol-summary.h`, `symtab-clones.h`, `ipa-cp.h`, `ipa-prop.h`, `ipa-fnsummary.h`.
- GIMPLE/SSA analysis: `gimple.h`, `gimple-walk.h`, `gimple-ssa.h`, `tree-ssa-operands.h`, `ssa-iterators.h`, `tree-phinodes.h`, `tree-ssanames.h`.
- Alias/modref structures: `alias.h`, `calls.h`, `ipa-modref-tree.h`, `ipa-modref.h`.
- LTO streaming: `tree-streamer.h`.
- Attribute/fnspec reasoning: `attr-fnspec.h`, `attribs.h`.

The code also relies on many global optimization flags and params, including strict aliasing controls, `flag_ipa_modref`, `flag_wpa`, `flag_ltrans`, `flag_errno_math`, and various `param_modref_*` bounds.

## Integration Points

- Alias analysis and memory disambiguation consume `modref_summary` data, especially the `loads` and `stores` trees.
- DSE-related consumers rely on `try_dse`, `kills`, and coarse global-memory flags.
- Pure/const discovery is fed by propagated mod/ref and nondeterminism facts.
- IPA clone/inlining flows interact through `update_signature` and `ipa_merge_modref_summary_after_inlining`.
- `ipa-param-manipulation.cc` is directly involved through parameter remapping after signature changes.
- LTO/WPA/LTRANS pipelines use the registered read/write hooks to preserve summaries across compilation stages.
- Call-site reasoning can query `ipa_modref_callee_reads_no_memory_p` as a fast consumer-facing predicate.

## Risks

- Precision is intentionally degraded in many fallback paths. Unknown calls, interposable targets, recursive SCCs, or alias-set instability can collapse summaries to broad "global" or "every base" forms, reducing optimization value.
- The file has two parallel summary representations (`modref_summary` and `modref_summary_lto`) with similar but not identical storage rules. Any divergence in behavior is a maintenance risk.
- Correctness depends on subtle interactions among `ECF_*` flags, `fnspec`, interposition rules, and exception behavior. Overstating precision here would create miscompilations, so many branches bias conservative.
- `update_signature` and inlining merge logic are sensitive to parameter remapping. A mismatch between clone adjustments and summary remap logic could corrupt mod/ref attribution.
- The SSA-based EAF propagation uses custom DFS/dataflow machinery and truncates precision when resource limits such as `param_modref_max_escape_points` are hit.

## Test/Build Signals

- The file is part of GCC pass registration, so successful build integration requires the pass constructors (`make_pass_modref`, `make_pass_ipa_modref`) and GTY-generated data (`gt-ipa-modref.h`) to remain consistent.
- Debug dumping is extensive. `dump_file` output around access recording, SCC propagation, streaming, and summary updates is a primary diagnostic signal for validating behavior.
- LTO-specific read/write code suggests test coverage should include normal compilation, WPA/LTRANS, cloning/signature changes, and inlining-heavy cases.
- Heuristic bounds such as `param_modref_max_tests`, `param_modref_max_escape_points`, and tree size caps are behavioral build signals: changing them can flip summaries from precise to collapsed.
