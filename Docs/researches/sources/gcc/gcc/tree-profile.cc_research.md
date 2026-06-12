# Research: sources/gcc/gcc/tree-profile.cc

## Purpose

`tree-profile.cc` implements GCC's tree/GIMPLE-side profiling instrumentation pass. It prepares GCOV-facing declarations, injects counter updates and value-profiling hooks into GIMPLE, supports MC/DC instrumentation for boolean decisions, and runs as a small IPA pass over the callgraph to either generate profiling data or apply profile-driven value-profile transformations.

## Important APIs/Data Structures

- `gimple_init_gcov_profiler()`: lazily builds the GCC tree declarations for runtime profiler entry points such as `__gcov_interval_profiler`, `__gcov_pow2_profiler`, `__gcov_topn_values_profiler`, `__gcov_indirect_call_profiler_v4`, `__gcov_average_profiler`, and `__gcov_ior_profiler`.
- `counter_update_method`: selects non-atomic, builtin-atomic, split-atomic, or partially atomic counter updates according to target capabilities and `-fprofile-update`.
- `gen_counter_update()` / `gen_assign_counter_update()`: central helpers that emit GIMPLE for counter increments, including split 64-bit updates through 32-bit atomics when needed.
- `gimple_gen_edge_profiler()`, `gimple_gen_interval_profiler()`, `gimple_gen_pow2_profiler()`, `gimple_gen_topn_values_profiler()`, `gimple_gen_ic_profiler()`, `gimple_gen_ic_func_profiler()`, `gimple_gen_time_profiler()`, `gimple_gen_average_profiler()`, `gimple_gen_ior_profiler()`: instrumentation entry points used by the profiling framework for specific counter kinds.
- `conds_ctx`: reusable per-function workspace for MC/DC analysis. It owns block vectors, topological indices, bitmaps, and temporary edge collections so the MC/DC CFG walk avoids repeated allocations.
- `ic_tuple_var`, `ic_tuple_counters_field`, `ic_tuple_callee_field`: synthesized TLS/global state used by indirect-call profiling to pass the observed callee and counter base between call sites and possible callees.
- `profile_filter_files` / `profile_exclude_files`: vectors of compiled `regex_t` filters backing `-fprofile-filter-files` and `-fprofile-exclude-files`.
- `tree_profiling()`: the main pass body that initializes coverage output, chooses update mode, walks every defined function, instruments or transforms bodies, repairs CFG/SSA/cgraph state, and finalizes coverage bookkeeping.
- `pass_ipa_tree_profile`: the small IPA pass wrapper returned by `make_pass_ipa_tree_profile()`.

## Control Flow

The pass entry is `tree_profiling()`. It begins with `coverage_init_file()`, computes the feasible counter update strategy from target atomic support, `gcov` counter width, and the requested profile-update mode, then asserts the symbol table is in `IPA_SSA` state.

After `init_node_map(true)` and profile-file filter parsing, it iterates `FOR_EACH_DEFINED_FUNCTION`. For each function it skips builtins, opted-out declarations, unsupported extern-inline coverage cases, and filtered source files. Thunks are expanded to GIMPLE for instrumentation when generating coverage, or read-only profile data is consumed when using profiles.

Inside each selected function, the pass pushes `cfun`, optionally fixes up CFG, then calls `branch_prob(thunk)`. That routine is the integration point that performs the bulk of tree-level branch and value profiling instrumentation, including MC/DC support and edge-counter creation. Additional function-entry indirect-call profiling is injected by `gimple_gen_ic_func_profiler()` when generating value profiles. In profile-use mode, `gimple_value_profile_transformations()` is applied when the right flags and read-profile status are present.

A second whole-callgraph walk drops `const`/`pure` assumptions invalidated by instrumentation, updates call statement virtual operands, cleans up CFG, updates SSA, and rebuilds cgraph edges. The pass then runs `handle_missing_profiles()`, tears down node maps and branch-probability state, and closes the coverage file with `coverage_finish_file()`.

The individual instrumentation helpers work by locating the relevant `gimple_stmt_iterator` or edge pending-statement list, materializing address/value operands into GIMPLE form, and inserting runtime calls or inline counter increments before the profiled operation executes.

## Dependencies

- GCC middle-end IR and CFG infrastructure: `tree`, `gimple`, `gimple-iterator`, `tree-cfg`, `cfghooks`, `cfganal`, `tree-into-ssa`, `ssa`, `tree-cfgcleanup`.
- Callgraph and IPA machinery: `cgraph`, `symbol-summary`, `symtab-thunks`, `simple_ipa_opt_pass`.
- Coverage and profiling subsystems: `coverage.h`, `profile.h`, `value-prof.h`.
- Folding and lowering helpers: `fold-const.h`, `gimplify.h`, `gimplify-me.h`, `stor-layout.h`, `varasm.h`.
- Target/runtime capability checks: `target.h`, `backend.h`, builtins for atomic ops, `targetm.have_libatomic`, `targetm.have_tls`.
- Regex support for source filtering: `xregex.h`.

## Integration Points

- Runs from the IPA pass pipeline via `make_pass_ipa_tree_profile()`.
- Consumes command-line state such as `flag_branch_probabilities`, `flag_test_coverage`, `flag_profile_values`, `flag_profile_update`, and value-profile transformation flags.
- Emits references to runtime GCOV helpers and coverage counter objects created by the coverage subsystem.
- Interacts with thunk expansion and readback through cgraph helpers.
- Repairs SSA, CFG, dominator information, and cgraph edges after instrumentation so downstream passes see valid IR.
- Uses source-location filtering to constrain instrumentation to selected source files.

## Risks

- Atomic update behavior is target-sensitive. On targets without full-width atomics, the pass may fall back to split updates or partially non-atomic behavior, which can reduce accuracy under concurrency.
- Instrumentation mutates entry CFG structure by splitting edges and inserting new blocks; any stale assumptions about dominance or PHI shape must be invalidated, which this file partially handles by freeing dominance info and rebuilding SSA/cgraph state.
- Indirect-call profiling relies on TLS-like state; the file explicitly disables it for IFUNC resolver paths because runtime TLS may not be available yet.
- MC/DC instrumentation assumes frontend discriminators group CFG blocks from the same boolean expression correctly. If that contract fails, masking and independence tracking can be wrong.
- Coverage and profiling intentionally strip `pure`/`const` properties from instrumented functions and call types. Missing a call-site update would leave incorrect alias or side-effect assumptions in the IR.

## Test/Build Signals

- The pass has an explicit `gate()` that limits execution to non-LTO compilation with branch-probability, coverage, or instrumentation enabled and no prior errors.
- It emits user-visible warnings when atomic profiling was requested but the target cannot fully support it.
- There are multiple `gcc_assert` checks around pass-state assumptions such as `IPA_SSA`.
- Dump hooks (`dump_function_header`, branch/SCEV dump infrastructure used elsewhere) provide observability during compiler debugging.
- The file ends by including `gt-tree-profile.h`, indicating GTY/GC-aware data in this unit participates in GCC's generated garbage-collection support and must remain compatible with gengtype-generated build products.
