# Research: sources/gcc/gcc/ira-int.h

## Purpose
`ira-int.h` is the internal contract for GCC's Integrated Register Allocator. It defines the core loop-tree, live-range, object, allocno, preference, copy, and target-cache data structures, plus the accessor macros, iterators, inline helpers, and cross-file function declarations that let IRA's implementation files share state without going through public frontend headers.

## Important APIs/data structures
- `struct ira_loop_tree_node`: represents either a basic-block node or loop-region node in IRA's custom tree, with parent/child links, per-region allocno maps, pressure summaries, and bitmap sets for allocnos/copies/modifications.
- `struct live_range`: linked range of program points for one `ira_object`, with auxiliary start/finish chains.
- `struct ira_object`: conflict and live-range carrier for one allocno subword, including conflict representation, hard-reg conflict sets, conflict-id numbering, and live-range list.
- `struct ira_allocno`: central allocation entity for a pseudo in a region, carrying class, assigned hard reg, frequency, memory/class costs, caller-save data, copy/pref links, cap relationships, object array, optional hard-reg cost vectors, and generic `add_data`.
- `struct ira_emit_data`: extra per-allocno payload used by `ira-emit.cc` for renamed regs and loop-border move optimization.
- `struct ira_allocno_pref` and `struct ira_allocno_copy`: graph nodes representing hard-reg preferences and copy/coalescing opportunities.
- `class target_ira_int`: target-specific cache of move costs, important classes, class relationships, prohibited moves, allocatable hard-reg tables, and scratch cost buffers.
- Iterator structs/macros: `FOR_EACH_ALLOCNO`, `FOR_EACH_OBJECT`, `FOR_EACH_ALLOCNO_OBJECT`, `FOR_EACH_PREF`, `FOR_EACH_COPY`, `FOR_EACH_OBJECT_CONFLICT`.
- Inline helpers such as `ira_init_register_move_cost_if_necessary`, `ira_need_caller_save_p`, `ira_subloop_allocnos_can_differ_p`, `ira_single_region_allocno_p`, and cost-vector lazy-allocation helpers.

## Control flow
- This header does not execute a pass itself, but it defines the sequencing contract between IRA stages.
- The declared high-level pipeline exposed here is:
  1. build/flatten allocator structures via `ira_build()` and related constructors;
  2. compute costs with `ira_init_costs()`, `ira_costs()`, and optionally `ira_tune_allocno_costs()`;
  3. build live ranges via `ira_create_allocno_live_ranges()` and compress/rebuild them as needed;
  4. build conflicts and color via `ira_build_conflicts()` and `ira_color()`;
  5. emit regional shuffles via `ira_initiate_emit_data()`, `ira_emit()`, and `ira_finish_emit_data()`;
  6. tear down shared state with `ira_destroy()`.
- Accessor macros like `ALLOCNO_*` and `OBJECT_*` enforce field-level conventions across files; most implementation logic depends on these rather than direct field access.
- The iterators define the canonical way to skip removed/null allocnos, objects, prefs, and copies, so traversal semantics are centralized here.
- Inline policy helpers encode key allocation decisions that are reused across translation units, especially around caller-save handling, subloop separation, and lazy hard-reg cost-vector materialization.

## Dependencies
- Includes `recog.h` and `function-abi.h` directly because many inline helpers depend on recognition data, machine modes, and ABI clobber semantics.
- Depends on broad GCC core types being included before it: RTL nodes, basic blocks, loops, hard-reg sets, register classes, bitmaps, and target hooks.
- Serves as the shared dependency hub for `ira-costs.cc`, `ira-lives.cc`, `ira-conflicts.cc`, `ira-color.cc`, `ira-emit.cc`, and `ira-build.cc`.
- `target_ira_int` ties the header to target-dependent register-class tables and move-cost initialization hooks.

## Integration points
- This header is the glue layer for the entire IRA subsystem; nearly every IRA source file imports it and exchanges state through its types/macros.
- `ira_allocno.add_data` is intentionally polymorphic and is rebound by different phases, with `ira-emit.cc` using it for `ira_emit_data`.
- Loop-tree APIs here connect CFG analysis to regional allocation, while live-range and conflict APIs connect liveness analysis to coloring.
- The public declarations expose where other GCC subsystems call into IRA, especially reload/LRA, dataflow, CFG loop traversal, and target move-cost logic.
- The `target_ira_int` cache is the integration surface between generic IRA logic and backend-specific register-class behavior.

## Risks
- Because this file centralizes internal layout, any field reordering, macro change, or iterator semantic change can ripple across all IRA implementation files.
- `ira_allocno` and `ira_object` are tightly packed, stateful structures with many phase-specific invariants; partial updates can create hard-to-debug corruption.
- The `add_data` and conflict-array indirection make the design flexible but also create hidden ownership/lifetime coupling between phases.
- Inline helpers encode nontrivial policy. A seemingly small change in `ira_subloop_allocnos_can_differ_p` or caller-save helpers can alter region splitting, spill strategy, or correctness.
- Because the header mixes declarations, state layout, and inline logic, mismatches between comment assumptions and implementation can silently propagate across the allocator.

## Test/build signals
- Build signal quality is high: because the whole IRA subsystem includes this header, API drift here usually causes widespread compile failures quickly.
- Runtime/regression signals are broader:
  - allocator correctness issues across all GCC targets;
  - changed IRA dumps for live ranges, conflicts, or class/cost selection;
  - bootstrap regressions caused by stale assumptions about field ownership or iterator behavior.
- Since this file has no direct tests, safe changes normally require at least successful bootstrap and targeted IRA-sensitive testsuite coverage.
