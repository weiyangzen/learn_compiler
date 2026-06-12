# Research: sources/gcc/libcpp/include/symtab.h

## Purpose
`symtab.h` defines the generic identifier hash-table layer used by libcpp and its front ends. It provides the storage model for interned strings and the callback-based table API on top of which `cpp_hashnode` objects are built.

## Important APIs/Data Structures
- `ht_identifier` is the canonical hash-table payload prefix. It stores the identifier bytes, length, and precomputed hash.
- `cpp_hash_table` / `struct ht` is the table object. It owns the obstack for identifier allocation, entry array, allocator callbacks, live-element counts, usage statistics, and an optional back-pointer to `cpp_reader`.
- `hashnode` is a pointer to `ht_identifier`, enabling embedding inside larger node types.
- Lookup and lifecycle APIs include `ht_create`, `ht_destroy`, `ht_lookup`, `ht_lookup_with_hash`, `ht_forall`, `ht_purge`, `ht_load`, and `ht_dump_statistics`.
- Hash helpers `HT_HASHSTEP` and `HT_HASHFINISH` define the table's string-hash accumulation scheme.

## Control Flow
- A client creates a table with `ht_create`, optionally customizes `alloc_node` / `alloc_subobject`, and then interns names through `ht_lookup` or `ht_lookup_with_hash`.
- Callbacks can traverse all entries with `ht_forall`, remove selected entries with `ht_purge`, or restore a saved table image with `ht_load`.
- `identifiers.cc` builds on this flow by supplying allocators that produce `cpp_hashnode` and `cpp_hashnode_extra` objects whose first field is an `ht_identifier`.

## Dependencies
- Includes `obstack.h` for arena-backed allocation.
- Forward-declares `cpp_reader` so the hash table can optionally expose reader context to callbacks.
- Uses GCC's `GTY` markup but otherwise stays relatively self-contained.

## Integration Points
- `cpplib.h` includes this header directly and layers `cpp_hashnode` semantics on top of it.
- `identifiers.cc` is the primary libcpp consumer, using the generic API to create the reader's main and extra identifier tables.
- Front ends can supply externally managed tables to `cpp_create_reader`, so this header forms a reuse boundary between libcpp and embedding compilers.

## Risks
- The abstraction depends on embedded-layout discipline: higher-level node types must keep `ht_identifier` at offset zero if they want to interoperate via `hashnode`.
- Callback-based allocation is flexible but easy to misuse; if `alloc_node` or `alloc_subobject` violate expected lifetimes, identifier or macro storage will fail indirectly.
- `ht_load` allows outside restoration of the entry array, which increases invariants around `entries_owned`, `nslots`, and `nelements`.

## Test/Build Signals
- The API exposes explicit statistics and purge/traversal support, which suggests it is expected to be inspected and stress-tested under heavy identifier loads.
- This header contains no runtime assertions itself, so major validation happens in consumers like `identifiers.cc` that enforce layout assumptions with static assertions.
