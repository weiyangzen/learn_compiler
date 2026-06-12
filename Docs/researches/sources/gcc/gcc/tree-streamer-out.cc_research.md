# Research: sources/gcc/gcc/tree-streamer-out.cc

## Purpose
`tree-streamer-out.cc` is the tree serialization writer for GCC's LTO streamer. It turns in-memory `tree` nodes into a stable on-disk representation by splitting emission into three layers: node header metadata, packed scalar/bitfield state, and pointer/reference payloads. The file is tuned for compactness and structural fidelity rather than for standalone semantics; many fields are intentionally omitted because readers or later fixup/type-merging stages reconstruct them.

## Important APIs/Data Structures
- `streamer_write_tree_header(output_block *, tree)`: emits the tag and any shape information needed to allocate the destination node on readback, such as vector length, BINFO base count, `CALL_EXPR` arg count, `OMP_CLAUSE` kind, or `RAW_DATA_CST` ownership metadata.
- `streamer_write_tree_bitfields(output_block *, tree)`: packs non-pointer state into a `bitpack_d`, delegating to structure-specific helpers like `pack_ts_base_value_fields`, `pack_ts_decl_common_value_fields`, `pack_ts_function_decl_value_fields`, and `pack_ts_type_common_value_fields`.
- `streamer_write_tree_body(output_block *, tree)`: walks pointer-bearing fields and emits them with `stream_write_tree_ref`, using per-TS helpers such as `write_ts_type_non_common_tree_pointers`, `write_ts_exp_tree_pointers`, `write_ts_block_tree_pointers`, and `write_ts_constructor_tree_pointers`.
- `output_block` and `lto_output_stream`: carry the destination section and byte stream.
- `tree`, `tree_code`, `LTO_tags`, `bitpack_d`: core serialization vocabulary.
- `streamer_write_string_cst` and the file-local `write_identifier`: special-case string and identifier interning through the string table.

## Control Flow
- Callers first emit a header with `streamer_write_tree_header`, then packed scalar fields with `streamer_write_tree_bitfields`, then references with `streamer_write_tree_body`.
- Header emission begins by mapping `TREE_CODE` to an `LTO_tags` record kind via `lto_tree_code_to_tag`, then writes variable-sized shape data only for nodes that need it.
- Bitfield emission branches by `CODE_CONTAINS_STRUCT(code, TS_...)`. This is the main normalization stage: it strips or rewrites host-specific details when offloading (`lto_stream_offload_p`), collapses locations for unsupported debug scopes, and emits only the fields the reader contract expects.
- Body emission repeats the same structural dispatch, but only for pointer members. Chain-like structures are serialized with `streamer_write_chain`, which terminates with `NULL_TREE`.
- Several helpers deliberately skip fields that are recovered elsewhere: `DECL_INITIAL`, `DECL_STRUCT_FUNCTION`, `TYPE_POINTER_TO`, `TYPE_REFERENCE_TO`, `TYPE_CANONICAL`, block subblock lists, C++-only BINFO metadata, and some OpenMP reduction gimple fragments.

## Dependencies
- Depends directly on GCC tree/GIMPLE infrastructure: `tree.h`, `gimple.h`, `cgraph.h`, `alias.h`, `stor-layout.h`, `target.h`, `backend.h`.
- Uses streamer support from `tree-streamer.h` and lower-level stream utilities such as `stream_write_tree_ref`, `streamer_write_record_start`, `streamer_write_bitpack`, and string-table writers.
- Relies on global mode/target state such as `lto_stream_offload_p`, `in_lto_p`, `flag_wpa`, `debug_info_level`, `all_translation_units`, and `streamer_dump_file`.

## Integration Points
- Paired tightly with the reader side declared in `tree-streamer.h` and implemented elsewhere; the writer's field order and omission policy must match reader allocation and fixup exactly.
- Feeds LTO section writers through `output_block`, including type, declaration, expression, OpenMP, and raw-data nodes.
- Interacts with type merging and fixup passes by omitting fields that those later stages recompute, especially canonical/variant links and some target-specific layout state.
- Supports debugging and instrumentation via `streamer_dump_file`, `print_node_brief`, and `lto_stats.num_tree_bodies_output`.

## Risks
- The file is highly layout-sensitive. Any mismatch between packed field order here and unpacking order on the reader side will silently corrupt trees.
- Offload handling intentionally drops host-specific modes/address-space meaning for some types and decls. If the read side or later relayout logic diverges, host/offload LTO can miscompile.
- Several fields are excluded on purpose. If another GCC subsystem starts depending on one of those fields being preserved through streaming, failures will show up far from the writer.
- `streamer_write_chain` assumes external vars/functions were already stripped from block scopes; violating that invariant trips assertions or perturbs decl merging.
- `RAW_DATA_CST` has dual encodings depending on ownership. Reader/writer disagreement there risks large constant corruption with shared backing data.

## Test/Build Signals
- Dense use of `gcc_assert`/`gcc_checking_assert` acts as an internal contract checker, especially for impossible tree shapes and omitted OpenMP reduction payloads.
- `streamer_dump_file` logging and `print_node_brief` provide traceability when debugging broken streams.
- `lto_stats.num_tree_bodies_output` is a runtime signal that this file participates in LTO streaming accounting.
- Practical validation is build-and-bootstrap/LTO round-trip behavior rather than unit tests; this file's correctness is mostly exercised by whole-compiler LTO and offloading test coverage.
