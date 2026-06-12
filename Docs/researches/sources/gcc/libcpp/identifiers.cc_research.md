# Research: sources/gcc/libcpp/identifiers.cc

## Purpose
`identifiers.cc` initializes, owns, and queries libcpp's identifier hash tables. It is the bridge between raw string identifiers and `cpp_hashnode` / `cpp_hashnode_extra` objects used throughout macro expansion, directive handling, and builtin-name recognition.

## Important APIs/Data Structures
- `alloc_node<Node>` is a small template allocator that creates zeroed identifier nodes in `pfile->hash_ob` and returns them as generic hash-table nodes.
- `_cpp_init_hashtable` sets up the primary and extra hash tables for a `cpp_reader`, creating them when callers pass `NULL`.
- `_cpp_destroy_hashtable` tears down owned tables and the shared obstack used for node allocation.
- `cpp_lookup` returns or creates a `cpp_hashnode` for a spelling.
- `cpp_defined` checks whether a given identifier currently names a macro.
- `cpp_forall_identifiers` iterates all identifiers via `ht_forall`.
- The file also seeds `pfile->spec_nodes` entries such as `defined`, `true`, `false`, `__VA_ARGS__`, and `__VA_OPT__`, marking the variadic special names with `NODE_DIAGNOSTIC`.

## Control Flow
- Reader initialization calls `_cpp_init_hashtable`. If the caller did not supply tables, the function allocates a main table of order 13 and an extra table of order 6, installs allocator callbacks, and initializes the shared allocation obstack.
- After the tables are attached to the reader, `_cpp_init_hashtable` immediately initializes directives and internal pragmas, then interns the special built-in identifiers into `spec_nodes`.
- Queries during preprocessing use `cpp_lookup` for insertion-capable lookup and `cpp_defined` for non-inserting lookup.
- Shutdown uses `_cpp_destroy_hashtable`, which only frees resources the reader owns.

## Dependencies
- Includes `cpplib.h` and `internal.h`, and depends on the hash-table API declared in `symtab.h` through `cpplib.h`.
- Uses `ht_create`, `ht_lookup`, `ht_destroy`, `ht_forall`, and obstack allocation helpers.
- Depends on `cpp_hashnode` and `cpp_hashnode_extra` layout, including static assertions that `ident` is the first field in both structs.

## Integration Points
- Every tokenization, macro, pragma, and directive path that manipulates identifiers ultimately depends on nodes managed here.
- `cpplib.h` exposes `cpp_lookup`, `cpp_defined`, `cpp_warn`, and `cpp_forall_identifiers`, making this file part of the stable public surface for front ends embedding libcpp.
- The special-node initialization is an integration seam with directive parsing and builtin expression handling.

## Risks
- Ownership is split between caller-supplied and libcpp-created tables. Misunderstanding `our_hashtable` / `our_extra_hashtable` semantics would create double-free or leak problems.
- The implementation assumes exact layout compatibility between `ht_identifier` and the leading field of libcpp node structs; the static assertions guard that, but any future structural change would be high impact.
- `cpp_defined` treats “macro-ness” as the source of truth, so any future node type extension must preserve `cpp_macro_p` semantics.

## Test/Build Signals
- The file is small, deterministic, and relies on compile-time layout assertions for a critical ABI-like invariant.
- Runtime validation signals include successful directive initialization and correct interning of special names, but there are no local tests in this file.
- Because all allocations are through obstacks and hash tables, build failures or crashes here would likely surface early during reader creation rather than deep in preprocessing.
