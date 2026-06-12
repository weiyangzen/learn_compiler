# Research: sources/gcc/gcc/tree-ssa-threadupdate.h

## Purpose
`tree-ssa-threadupdate.h` declares the shared data structures and registry interfaces that connect jump-thread discovery to CFG/SSA update. It is the contract both forward and backward threaders use to describe thread paths and request realization.

## Important APIs and data structures
The header defines the path vocabulary:
- `jump_thread_edge_type` identifies the role of each edge in a path: `EDGE_START_JUMP_THREAD`, `EDGE_COPY_SRC_BLOCK`, `EDGE_COPY_SRC_JOINER_BLOCK`, and `EDGE_NO_COPY_SRC_BLOCK`.
- `jump_thread_edge` packages an `edge` pointer with one of those roles.
- `jump_thread_path_allocator` owns obstack-backed allocation for `jump_thread_edge` objects and path vectors.

It also declares the registry hierarchy:
- `jt_path_registry` is the abstract base class with `register_jump_thread`, `thread_through_all_blocks`, `push_edge`, `allocate_thread_path`, and `debug`.
- `fwd_jt_path_registry` specializes it for the forward threader and adds `remove_jump_threads_including`.
- `back_jt_path_registry` specializes it for the backward threader.

Additional shared declarations include:
- `removed_edges`, the hash policy for tracking deleted edges.
- `estimate_threading_killed_stmts`.
- `bb_dom_status` and `determine_bb_domination_status`.
- `free_dom_edge_info`.

## Control flow
The header establishes a two-phase control model:
1. Discovery code allocates a path, pushes typed edges into it, and calls `register_jump_thread`.
2. Once all candidates are queued, a client calls `thread_through_all_blocks`, which delegates to the appropriate subclass-specific CFG updater.

The distinct registry subclasses encode two execution strategies without changing the path-registration API. Forward threading uses a custom copier aimed at one/two copied blocks, while backward threading uses a generic region copier.

## Dependencies
The header depends on GCC CFG types (`edge`, `basic_block`, `loop`), containers (`vec`, `hash_table`, `obstack`), and internal macros like `DISABLE_COPY_AND_ASSIGN`. It is also tightly coupled to implementation details in `tree-ssa-threadupdate.cc`, which provides all behavior for the registry methods and helpers.

Cross-file dependencies inside this work item are strong:
- `tree-ssa-threadedge.cc` constructs forward paths against this API.
- `tree-ssa-threadbackward.cc` subclasses `back_jt_path_registry`.

## Integration points
This header is the main integration seam for all jump-threading code:
- Discovery code uses `jump_thread_edge_type`, `jump_thread_edge`, `push_edge`, and `register_jump_thread`.
- CFG update code uses the registry subclasses.
- Profitability logic in discovery code calls `estimate_threading_killed_stmts` and `determine_bb_domination_status`.
- Cleanup code can invalidate pending work through `remove_jump_threads_including`.

Because the path representation is shared, this header effectively standardizes how a jump-thread opportunity is serialized across the pass pipeline.

## Risks
The main risk is semantic drift between path producers and path consumers. The meaning of edge types such as `EDGE_COPY_SRC_JOINER_BLOCK` and `EDGE_NO_COPY_SRC_BLOCK` is not documented in the type system itself; correctness depends on all producers constructing paths in the precise format the updater expects.

The obstack-based allocator improves allocation cost but also means path lifetime is managed in a custom way, so misuse can lead to leaks or stale references if code assumes normal ownership.

Another risk is that the abstract interface is intentionally narrow. If future threading logic needs more metadata than "ordered typed edges," the current contract may become strained or require intrusive changes.

## Test/build signals
Build-time health is straightforward: if implementations in `tree-ssa-threadupdate.cc` diverge from these declarations, compilation or linking fails. Runtime health is observable through `debug()` on registries and through successful end-to-end threading when producers construct valid paths.

The helper declarations are also useful behavioral signals:
- `estimate_threading_killed_stmts` must stay consistent with forward profitability heuristics.
- `determine_bb_domination_status` must stay consistent with backward profitability and loop-safety checks.

Because this header defines the shared path contract, compatibility tests between producer files and the updater are the highest-value regression checks.
