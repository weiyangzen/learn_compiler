# Research: sources/gcc/gcc/tree-streamer-in.cc

## Purpose
This file implements the tree-deserialization half of GCC’s streamer/LTO machinery. It reconstructs tree nodes from serialized input blocks by allocating the right node shape, unpacking non-pointer bitfields, and then reading pointer fields and structural links in a second phase.

## Important APIs/Data Structures
- Front-end entry helpers:
  - `streamer_read_string_cst()`
  - `input_identifier()`
  - `streamer_read_chain()`
  - `streamer_get_pickled_tree()`
- Allocation stage:
  - `streamer_alloc_tree()`: maps `LTO_tags` to `tree_code` and allocates the appropriate node shape.
- Bitfield stage:
  - `streamer_read_tree_bitfields()`
  - many `unpack_ts_*_value_fields()` helpers for `TS_BASE`, `TS_DECL_COMMON`, `TS_FUNCTION_DECL`, `TS_TYPE_COMMON`, `TS_OMP_CLAUSE`, and others.
- Pointer/body stage:
  - `streamer_read_tree_body()`
  - many `lto_input_ts_*_tree_pointers()` helpers for vectors, complex constants, decls, types, blocks, constructors, raw data, and OMP clauses.
- Supporting state lives in `data_in`, `lto_input_block`, reader caches, location caches, and globally known target/LTO hooks.

## Control Flow
Deserialization is deliberately split into phases. `streamer_alloc_tree()` first reads enough serialized metadata to allocate the correct tree node: strings and identifiers come from the indexed string table, vectors and binfo nodes use lengths read from the stream, `CALL_EXPR` and `OMP_CLAUSE` need custom builders, raw data constants may temporarily store an offset, and ordinary nodes use `make_node(code)`. SSA names are explicitly excluded from this path because only versions are streamed elsewhere.

Once the shell node exists, `streamer_read_tree_bitfields()` reads a packed bitfield blob and dispatches by tree structure kind. The helper routines restore flags, modes, source locations, builtin function identity, type precision/alignment, constructor lengths, OpenMP clause enums, optimization/target-option payloads, and other non-pointer fields. Several target-specific sanity checks happen here, such as validating builtin codes and reconstructing aggregate modes or target options under accelerator builds.

`streamer_read_tree_body()` performs the pointer pass. It dispatches across structural classes (`TS_TYPED`, `TS_DECL_COMMON`, `TS_TYPE_NON_COMMON`, `TS_EXP`, `TS_BLOCK`, `TS_BINFO`, `TS_CONSTRUCTOR`, etc.) and uses `stream_read_tree_ref()` recursively to restore referenced nodes. Some relationships are intentionally rebuilt instead of streamed verbatim: type variant links and canonical types are reset for later fixup, block subblock chains are reconstructed from `BLOCK_SUPERCONTEXT`, translation-unit/global blocks are rehooked, and raw data constants resolve their temporary offset against a streamed owner `STRING_CST`.

## Dependencies
- Core tree and GIMPLE definitions from `tree.h` and `gimple.h`.
- Streamer interfaces from `tree-streamer.h`.
- String table support from `stringpool.h`.
- Call graph/LTO context from `cgraph.h`.
- Builtin/OMP/target option enums and hooks from `builtins.h`, `gomp-constants.h`, `opts.h`, `stor-layout.h`, `target.h`, and `hooks.h`.
- Target hooks such as `targetm.builtin_decl` and `targetm.target_option.post_stream_in`.

## Integration Points
This file is a core dependency of LTO/WPA and any GCC subsystem that reloads trees from serialized form. It plugs into reader caches, source-location caches, target option restoration, builtin registration, and later type/block fixup stages. The produced nodes are not fully independent objects yet; later passes complete canonical-type rebuilding, pointer/reference caches, and body attachment.

## Risks
- The bitfield unpackers are layout-sensitive: any writer/reader mismatch in field order, width, or conditional presence can corrupt deserialization silently.
- Several fields are intentionally not streamed and must be reconstructed later; missing a fixup stage would leave malformed trees.
- Target-dependent builtin or option restoration can fail at read time, producing hard `fatal_error` conditions if the incoming stream references unavailable target features.
- The file duplicates include dependencies and contains many special cases (`ACCEL_COMPILER`, raw data offsets, OMP clauses), making maintenance brittle across tree-structure evolution.

## Test/Build Signals
Successful LTO/tree streaming round-trips are the primary signal. Additional confidence comes from no `fatal_error` on builtin restoration, correct source locations and block hierarchies after reading, valid reconstructed raw data/string ownership, and downstream passes accepting the resulting trees without type or structural ICEs.
