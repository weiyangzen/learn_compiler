# Research: sources/gcc/libcc1/callbacks.cc

## Purpose
Implements the runtime registry that maps incoming RPC method names to callable plugin handlers inside libcc1.

## Important APIs and Data Structures
- Local `struct method` stores a method name and `callback_ftype *`.
- `hash_method` and `eq_method` adapt `struct method` to GCC's `htab_t`.
- `cc1_plugin::callbacks` constructor creates the registry with allocator hooks.
- `add_callback` inserts a new method entry.
- `find_callback` looks up a method by name.

## Control Flow
Construction allocates a hashtable with custom hashing, equality, and freeing behavior. `add_callback` forms a stack key, finds or creates an insertion slot, allocates a heap `method`, and copies the pair into the table. `find_callback` uses the same key-shape to search and returns the registered function pointer or `NULL`.

## Dependencies
Depends on `callbacks.hh`, GCC's `libiberty` hashtable APIs, and allocation helpers like `XNEW`/`xcalloc`.

## Integration Points
The surrounding RPC/connection layer dispatches incoming method names through this registry. It is a small but central component linking protocol-level names to compiler service implementations.

## Risks
`add_callback` does not guard against duplicate registrations; repeated insertion for the same name will overwrite the slot with a newly allocated entry and rely on hashtable semantics for cleanup. The registry keys are stored as borrowed `const char *`, so caller-provided name lifetimes must be effectively static.

## Test/Build Signals
No direct test file is listed, but any libcc1 RPC dispatch path depends on this registry behaving correctly. Build success confirms that the `libiberty` hashtable ABI matches the wrapper code here.
