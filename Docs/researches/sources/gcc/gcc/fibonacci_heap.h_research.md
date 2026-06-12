# Research: sources/gcc/gcc/fibonacci_heap.h

## Purpose
`fibonacci_heap.h` implements GCC's templated Fibonacci heap. It provides an amortized-efficient priority queue with O(1) insert/decrease-key/union and O(log n) amortized extract-min, using GCC's `pool_allocator` for node storage.

## Important APIs/Data Structures
- `template<class K, class V> class fibonacci_node`: stores key, data pointer, parent/child links, circular sibling links, degree, and mark bit.
- `template<class K, class V> class fibonacci_heap`: stores node count, minimum root, root-list anchor, global minimum key, allocator pointer, and allocator ownership flag.
- Public heap APIs: `insert`, `empty`, `nodes`, `min_key`, `replace_key`, `decrease_key`, `replace_key_data`, `extract_min`, `min`, `replace_data`, `delete_node`, and `union_with`.
- Node operations: `remove`, `link`, `insert_after`, and `insert_before`.
- Heap internals: `insert_root`, `cut`, `cascading_cut`, `extract_minimum_node`, `remove_root`, and `consolidate`.

## Control Flow
Insertion allocates or initializes a node, puts it in the circular root list, updates `m_min`, and increments `m_nodes`. Decreasing a key updates the node, cuts it from its parent if heap order is violated, performs cascading cuts through marked ancestors, and refreshes the minimum pointer.

Extraction removes `m_min`, promotes all of its children to the root list, removes the old root, decrements the count, and consolidates roots of equal degree until each degree has at most one root. Deletion forces a node to the constructor-provided global minimum key, verifies it became `m_min`, and extracts it. Union splices two circular root lists and deletes the emptied heap object after transferring ownership of its live nodes.

## Dependencies
- Requires GCC allocation support through `pool_allocator`.
- Uses GCC assertion utilities such as `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable`.
- Uses placement new, destructor calls, `std::swap`, `memset`, and template key comparison operators.

## Integration Points
- Used as a general priority queue in GCC subsystems such as analyzer graph worklists, inlining badness queues, basic-block reordering, and tracing.
- `fibonacci_heap.cc` provides local selftest coverage.
- External callers retain node handles from `insert` when they need later `decrease_key`, `replace_key`, or deletion.
- `union_with` requires heaps to share an allocator, which callers must arrange when merging heaps.

## Risks
- The implementation stores `V *`; callers own data lifetime and must not outlive pointed-to objects accidentally.
- `m_global_min_key` must compare no greater than any valid key; otherwise `delete_node` can fail to force the target node to minimum.
- `union_with` deletes one of the heap objects and invalidates assumptions about which heap pointer remains authoritative.
- The destructor behaves differently for owned and shared allocators; shared-allocator heaps explicitly remove nodes, while owned allocator heaps rely on allocator destruction for storage.
- `consolidate` assumes the fixed degree array bound `1 + 8 * sizeof(long)` is sufficient and checks this in checking builds.

## Test/Build Signals
- `fibonacci_heap.cc` selftests cover empty operations, ordered extraction, key replacement, duplicates, union, equal-key union, and custom key types.
- Template build coverage depends on users instantiating representative key/data combinations.
- Checking builds can catch allocator mismatches, impossible degrees, and invalid minimum forcing.
