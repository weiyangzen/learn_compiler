# Research: sources/gcc/include/fibheap.h

## Purpose
This header declares a Fibonacci heap API for priority-queue workloads where fast amortized insert, union, and decrease-key behavior is valuable. It exposes both the heap container and node handles so callers can retain references for later key updates or deletion.

## Important APIs/data structures
The key type is `fibheapkey_t` (`long`). `fibheap_t` points to a `struct fibheap` containing a node count, the current minimum node, and the root list. `fibnode_t` points to a `struct fibnode` with parent/child/sibling pointers, key, `void *data`, and bitfields for `degree` and `mark`. Declared operations cover lifecycle and mutations: `fibheap_new`, `fibheap_insert`, `fibheap_empty`, `fibheap_min_key`, `fibheap_min`, `fibheap_replace_key`, `fibheap_replace_key_data`, `fibheap_replace_data`, `fibheap_extract_min`, `fibheap_delete_node`, `fibheap_delete`, and `fibheap_union`.

## Control flow
The header comments summarize expected algorithmic behavior. Callers typically create a heap, insert `(key, data)` pairs and receive node handles, inspect or extract the minimum, and use node handles to decrease/replace keys or delete specific nodes. `fibheap_union` merges two heaps. Because node handles are stable API objects, later operations can avoid search and act directly on the heap structure.

## Dependencies
It includes `ansidecl.h` and depends on standard integral and pointer types. The bitfield layout has a conditional branch for GCC plus small-int targets, so binary layout depends on compilation environment. Implementations must provide the actual heap algorithms.

## Integration points
This API fits compiler analyses and graph algorithms that need meldable priority queues. The `void *data` payload lets clients store arbitrary analysis objects without coupling the heap to a specific GCC data structure.

## Risks
The exposed node structure means callers can, intentionally or accidentally, depend on internal layout or even mutate fields directly, which would break heap invariants. `fibheapkey_t` being `long` fixes comparison width and signedness globally. The header gives asymptotic expectations but no explicit ownership rules for `data`, so deletion/extraction semantics for payload objects remain the caller's responsibility.

## Test/build signals
The comments explicitly document amortized and worst-case expectations, indicating algorithmic performance matters to consumers. Good validation would cover min maintenance, decrease-key cascading behavior, deletion by handle, heap union correctness, and payload preservation. Cross-build checks should verify the bitfield definition remains compatible on unusual integer-size targets.
