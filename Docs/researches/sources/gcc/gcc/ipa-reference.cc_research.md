# Research: sources/gcc/gcc/ipa-reference.cc

## Purpose
This file implements GCC’s interprocedural static-reference analysis. It discovers which compilation-unit statics each function reads or writes, propagates those effects through the callgraph, materializes compact optimization summaries, and serializes them for LTO.

## Important APIs/Data Structures
- Summary records:
  - `ipa_reference_local_vars_info_d`: per-function local `statics_read` and `statics_written`.
  - `ipa_reference_global_vars_info_d`: transitive read/write sets after propagation.
  - `ipa_reference_optimization_summary_d`: persistent summary stored after analysis.
  - `ipa_reference_vars_info_d`: bundles local and global data during the pass.
- Global analysis state:
  - `ipa_reference_vars_map`: `tree -> uid` map for bitmap indexing.
  - `reference_vars_to_consider`: reverse mapping used for dumps and LTO emission.
  - Sentinel bitmaps `all_module_statics`, `no_module_statics`, and `ignore_module_statics`.
  - `local_info_obstack` and `optimization_summary_obstack` for bitmap lifetime management.
- Summary managers:
  - `ipa_ref_var_info_summary_t`
  - `ipa_ref_opt_summary_t`
- Public API implementations:
  - `ipa_reference_get_read_global()`
  - `ipa_reference_get_written_global()`
  - `ipa_reference_var_uid()`
  - `ipa_reference_cc_finalize()`
- Pass and serialization hooks:
  - `propagate()`
  - `ipa_reference_write_optimization_summary()`
  - `ipa_reference_read_optimization_summary()`
  - `make_pass_ipa_reference()`

## Control Flow
1. `propagate()` is the pass entrypoint. It dumps cgraph state when requested, runs `ipa_discover_variable_flags()`, and calls `generate_summary()`.
2. `ipa_init()` prepares maps, hooks, summary tables, and bitmap obstacks. `generate_summary()` then:
   - Marks statics touched by `-fno-ipa-reference` functions into `ignore_module_statics`.
   - Calls `analyze_function()` on each eligible defined function.
3. `analyze_function()` iterates each function’s `ipa_ref` edges, filters to analyzable local statics, interns them into the UID map, and sets local read/write bits. Stores on paths that cannot return are ignored, and fully non-returning functions clear their write set.
4. `propagate()` computes a reduced postorder over the callgraph with `ignore_edge_p()`, collapses SCCs, seeds global sets from local sets, and merges callee effects via `propagate_bits()`.
5. Availability and flags matter throughout propagation:
   - `ECF_CONST` suppresses read effects.
   - `ECF_PURE` or non-returning calls suppress write effects.
   - Interposable or indirect calls can force “read all” and “write all”.
6. After propagation, the pass creates `ipa_reference_optimization_summary_d` objects for non-inline-clone functions unless the result is the unhelpful maximal “read all, write all” case.
7. The pass then destroys temporary local summaries, releases the local bitmap obstack, and returns `TODO_remove_functions` only if `ipa_discover_variable_flags()` requested cleanup.
8. LTO support is split into:
   - `ipa_reference_write_optimization_summary()`: emits only summaries relevant to the current partition, plus the variable universe needed to decode them.
   - `ipa_reference_read_optimization_summary()`: reconstructs the UID map and per-function bitmaps from `LTO_section_ipa_reference`.
9. `ipa_reference_cc_finalize()` releases persistent state and unregisters hooks so the compiler can rerun in the same process.

## Dependencies
- Direct includes show tight coupling with GCC’s callgraph, tree, GIMPLE, streaming, and summary infrastructure: `cgraph.h`, `data-streamer.h`, `ipa-utils.h`, `symbol-summary.h`, and related core headers.
- The analysis consumes `ipa_ref` lists produced elsewhere in the symbol-table/callgraph pipeline.
- LTO support depends on `lto_simple_output_block`, `lto_input_block`, `lto_symtab_encoder`, and variable decl streaming helpers.
- Removal tracking depends on a varpool removal hook to keep the UID map from retaining dead declarations.

## Integration Points
- The getters declared in `ipa-reference.h` are the stable interface consumed by later optimizations that want more precise static clobber information.
- `ipa-pure-const.cc` and other IPA passes rely on the same callgraph availability and flag model, so this pass is part of a broader effect-analysis ecosystem.
- The pass integrates with WPA/LTRANS through dedicated optimization-summary serialization rather than raw per-function local state.
- `toplev::finalize` is expected to call `ipa_reference_cc_finalize()`, making lifecycle cleanup part of normal compiler integration.

## Risks
- The analysis is intentionally conservative around interposable functions, indirect calls, and disabled-per-function optimization flags; one bad classification can collapse precision to “all statics”.
- Sentinel bitmaps (`all_module_statics`, `no_module_statics`) save memory but require every caller and serializer path to preserve the sentinel semantics exactly.
- UID assignment is process-global for the pass run and is rebuilt during LTO reads; mismatches between emitted variables and reconstructed IDs would invalidate summaries.
- Ignoring address-taken, volatile, readonly, public, or preserved variables simplifies the model but can hide optimization opportunities and makes precision highly dependent on frontend annotations.
- Same-process rerun safety relies on explicit finalize logic and hook removal; missing cleanup would leave stale maps or obstacle-allocated bitmaps behind.

## Test/Build Signals
- The file has multiple dump paths (`dump_static_vars_set_to_file`, detailed cycle dumps, LTO read/write dumps), which is a strong sign it has historically needed regression debugging support.
- The pass returns standard TODO flags and registers as `"static-var"`, so normal GCC pass pipelines and IPA regression tests exercise it directly.
- Serialization code has a fatal error when an LTRANS unit is missing the summary section, showing that LTO consistency is treated as a hard contract.
- `gcc_checking_assert` usage and explicit cleanup hooks indicate this code expects debug builds and repeated compiler invocations to catch state-management bugs.
