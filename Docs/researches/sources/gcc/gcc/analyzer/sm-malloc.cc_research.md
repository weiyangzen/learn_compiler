# Research: sources/gcc/gcc/analyzer/sm-malloc.cc

## Purpose
`sm-malloc.cc` is the analyzer’s main dynamic-allocation checker. It tracks allocations, frees, reallocations, nullness checks, attribute-driven custom allocators/deallocators, and several misuse classes including double free, mismatched deallocation, leak, use-after-free, null dereference, and dereference-before-check.

## Important APIs/Data Structures
- `resource_state` classifies the abstract states: `RS_START`, `RS_ASSUMED_NON_NULL`, `RS_NULL`, `RS_NON_HEAP`, `RS_STOP`, `RS_UNCHECKED`, `RS_NONNULL`, and `RS_FREED`.
- `allocation_state` extends `state_machine::state` with `resource_state`, expected `deallocator_set`, and concrete `deallocator`.
- `assumed_non_null_state` records the `frame_region` where a non-null assumption was made after a dereference.
- `deallocator`, `standard_deallocator`, `custom_deallocator`, `deallocator_set`, `standard_deallocator_set`, and `custom_deallocator_set` model valid allocator/deallocator pairings, including `__attribute__((malloc(DEALLOCATOR)))`.
- `malloc_state_machine` stores the built-in families (`free`, scalar `delete`, vector `delete[]`, `realloc`), frame-keyed assumed-non-null states, custom deallocator caches, and state-graph export hooks.

## Control Flow
- Constructor setup creates standard allocator/deallocator families plus special states `null`, `non-heap`, and `stop`.
- `get_default_state` classifies literal zero as `null` and region-backed pointers into code/globals/stack/readonly memory as `non-heap`.
- `on_stmt` is the main dispatcher:
  - allocator calls (`malloc`, `calloc`, `strdup`, `operator new`, custom malloc-attributed functions) transition lhs to `unchecked` or `nonnull`;
  - deallocator calls (`free`, `delete`, custom deallocators) delegate to `on_deallocator_call`;
  - `realloc` delegates to `on_realloc_call`;
  - `alloca` returns become `non-heap`;
  - dereferences scan GIMPLE operands for `MEM_REF` and issue `possible_null_deref`, `null_deref`, or `use_after_free` as appropriate;
  - equality/inequality checks after an already assumed dereference can trigger `deref_before_check`.
- `check_call_preconditions` enforces `nonnull` and `nonnull_if_nonzero` attributes before calls, warning on null or possibly-null arguments and optionally refining state.
- `on_condition` refines `unchecked` pointers into `nonnull` or `null` when compared with zero.
- `on_phi` and `on_zero_assignment` normalize explicit zero assignments to `null`.
- `on_pop_frame` clears frame-local `assumed-non-null` states when a stack frame exits.
- `can_purge_p` preserves only actively allocated states (`unchecked`/`nonnull`) against purge so leaks can still be found.
- `maybe_get_merged_states_nonequal` allows `assumed-non-null` to merge back into `start`, reducing graph fragmentation.
- Region-model integration hooks `on_realloc_with_move` and `transition_ptr_sval_non_null` update checker state during memory-model operations outside the direct `on_stmt` path.

## Dependencies
- Heavy dependencies on analyzer internals: `region-model.h`, `program-state.h`, `call_details.h`, `checker-event.h`, `exploded-graph.h`, `ana-state-to-diagnostic-state.h`, and `inlining-iterator.h`.
- Uses GCC attribute metadata (`nonnull`, `nonnull_if_nonzero`, `malloc`, `returns_nonnull`) and target address-space hooks.
- Integrates with `analyzer_state_graph` and SARIF-like state export properties for dynamic-allocation visualization.

## Integration Points
- Exposed via `make_malloc_state_machine(logger *)` and loaded by `sm.cc`.
- The checker coordinates tightly with region-model call handling: custom allocator discovery, realloc move semantics, and post-call memory updates all feed back into the state machine.
- `add_state_to_state_graph` exports allocation state, expected deallocators, and actual deallocator names onto state-graph nodes for downstream tooling.
- The file extends analyzer behavior beyond the checker object itself by defining `region_model::on_realloc_with_move`.

## Risks
- This file mixes direct statement matching, attribute-driven policy, and region-model callbacks, so regressions can appear when only one path is updated.
- `assumed_non_null` is path- and frame-sensitive; if frame indexing or inlining metadata changes, deref-before-check suppression could become noisy.
- Custom allocator/deallocator handling relies on attribute correctness and stable canonicalization of deallocator sets; malformed attributes or missed canonicalization would skew mismatch diagnostics.
- The checker intentionally treats many unknown mutable calls as potentially freeing pointers, which is safe but imprecise.

## Test/Build Signals
- Guarded by `ENABLE_ANALYZER`.
- Comments reference `sm-malloc.dot` as the synchronization artifact for the state model.
- The file is structured around many dedicated diagnostic subclasses and hook overrides, which implies broad analyzer tests depend on this checker even though no local `CHECKING_P` block is shown in the inspected sections.
