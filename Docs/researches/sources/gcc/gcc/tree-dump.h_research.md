# Research: sources/gcc/gcc/tree-dump.h

## Purpose
This header declares the shared state and helper APIs for GCC’s tree dump engine. It defines the queueing model, node bookkeeping structures, and the small public surface used by code that emits or extends textual tree dumps.

## Important APIs/Data Structures
- Flag constants for queueing behavior:
  - `DUMP_NONE`
  - `DUMP_BINFO`
- `dump_node_info`
  - `index`
  - `binfo_p`
- `dump_queue`
  - `splay_tree_node node`
  - `dump_queue *next`
- `dump_info`
  - output stream
  - root node
  - active dump flags
  - numbering state
  - current formatting column
  - live queue, free list, and visited-node `splay_tree`
- Helper macro:
  - `dump_child(field, child)` expands to `queue_and_dump_index`
- Exported functions include `dump_pointer`, `dump_int`, `dump_string`, `dump_string_field`, `queue_and_dump_index`, `queue_and_dump_type`, and `dump_flag`.

## Control Flow
- The implementation in `tree-dump.cc` fills `dump_info`, uses the queue fields to perform breadth-first emission, and consults `nodes` to avoid dumping the same tree twice.
- Callers typically interact only through high-level helpers such as `dump_node` in the implementation file, while helper functions in this header support structured field emission from specialized dump code.

## Dependencies
- `splay-tree.h` for visited-node tracking keyed by tree pointer.
- `dumpfile.h` for `dump_flags_t`.
- Requires tree types to be available to users of the declared functions.

## Integration Points
- Serves as the common contract between `tree-dump.cc` and any other GCC component that wants to queue child nodes or emit standardized dump fields.
- The `dump_child` macro makes custom dump code read consistently with the built-in switch logic in `tree-dump.cc`.

## Risks
- The header exposes raw structs rather than opaque handles, so implementation changes can ripple into users.
- Queue node and splay-tree ownership are manual; consumers extending the implementation must preserve the allocation and cleanup discipline expected by `tree-dump.cc`.
- `DUMP_BINFO` is a semantic hint, not a new type, so misuse can cause ordinary `TREE_VEC` nodes to be rendered with `binfo` semantics.

## Test/Build Signals
- Build signal: dump extensions that include this header should continue to compile as long as the struct layout and helper declarations remain stable.
- Behavioral signal: any regression in node numbering, deduplication, or `binfo` rendering usually points back to contracts defined here and implemented in `tree-dump.cc`.
