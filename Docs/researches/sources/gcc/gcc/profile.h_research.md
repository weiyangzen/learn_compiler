# Research: sources/gcc/gcc/profile.h

## Purpose

`profile.h` declares the public interface for GCC's CFG profiling support centered on edge/basic-block gcov counts and instrumentation helpers. It provides the small shared data structures and globals that `profile.cc` and related profiling modules use to communicate.

This header is intentionally narrow: it exposes profiling state and helper declarations, while most algorithms live elsewhere.

## Important APIs And Data Structures

- `struct edge_profile_info`:
  - `count_valid`: whether an edge count is known.
  - `on_tree`: whether the edge is part of the chosen spanning tree.
  - `ignore`: whether profiling logic should treat the edge as nonexistent.
- `EDGE_INFO(e)`: cast macro from `edge::aux` to `edge_profile_info *`.
- Shared gcov count stores:
  - `extern vec<gcov_type> bb_gcov_counts`
  - `extern hash_map<edge,gcov_type> *edge_gcov_counts`
- Inline accessors:
  - `edge_gcov_count(edge e)`: inserts or retrieves a per-edge count, initializing missing entries to zero.
  - `bb_gcov_count(basic_block bb)`: indexed access into `bb_gcov_counts`.
- Other public declarations:
  - working-set helpers `find_working_set`, `add_working_set`, `get_working_sets`
  - CFG smoothing / node-map helpers `mcf_smooth_cfg`, `sum_edge_counts`, `init_node_map`, `del_node_map`
  - profile-summary globals `profile_info`, `gcov_profile_info`
  - `coverage_instrumentation_p()`

## Control Flow

- This header itself contains very little algorithmic flow.
- Callers that own an `edge` use `EDGE_INFO(e)` to interpret `e->aux` as profiling metadata after aux allocation has been performed.
- `edge_gcov_count` performs lazy map population:
  - It calls `get_or_insert`.
  - If the edge was not present, it initializes the stored count to zero.
  - It returns a reference so callers can both read and update counts in place.
- `bb_gcov_count` is a direct vector-index reference accessor.
- Higher-level profiling passes are expected to allocate aux storage, fill `edge_profile_info`, and manage the globals declared here.

## Dependencies

- The header assumes GCC CFG types such as `edge`, `basic_block`, `vec`, `hash_map`, and `gcov_type` are already visible to consumers.
- It forward-declares `gcov_working_set_t` via typedef and references `gcov_summary`.
- It depends on callers respecting GCC's convention that `edge::aux` is temporarily owned by the profiling subsystem when these helpers are active.

## Integration Points

- `profile.cc` is the main producer/consumer of `edge_profile_info`, `bb_gcov_counts`, and `edge_gcov_counts`.
- CFG smoothing and working-set analysis are declared here but implemented elsewhere, making this header the coordination point between profile reconstruction and supporting algorithms.
- Other compiler components can use `coverage_instrumentation_p()` to test whether profile/coverage instrumentation is active.
- The `profile_info` and `gcov_profile_info` globals connect this interface to the most recently read coverage summary state.

## Risks

- `EDGE_INFO(e)` is an unchecked cast macro over `e->aux`; misuse before aux allocation or after aux reuse would be unsafe.
- `bb_gcov_count` assumes `bb_gcov_counts` has already been sized to cover `bb->index`.
- `edge_gcov_count` depends on `edge_gcov_counts` being initialized, so lifecycle ordering matters.
- Because many algorithms are declared but not implemented here, consumers need to understand whether a declaration is merely available or whether its required state has been established by the current pass.

## Test/Build Signals

- The inline accessors are simple, but they encode important ownership assumptions about `edge::aux` and the global count containers.
- The header's small size and external declarations indicate it is part of a broader profiling subsystem contract rather than a standalone component.
- Build/integration correctness depends on consistent initialization and teardown in profiling passes, especially `profile.cc`.
