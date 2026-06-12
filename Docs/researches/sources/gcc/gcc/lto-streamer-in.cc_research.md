# Research: sources/gcc/gcc/lto-streamer-in.cc

## Purpose
`lto-streamer-in.cc` reconstructs GCC internal IR from serialized LTO sections. It handles raw byte reads, path/location rebuilding, declaration-reference resolution, tree and SCC materialization, CFG and EH reconstruction, function/constructor body input, top-level asm input, offload mode-table input, and reader-side lifetime management for cached strings and locations.

## Important APIs and Data Structures
- Reader-global caches:
  `string_slot_allocator`, `file_name_hash_table`, `file_name_obstack`, `string_pair_map_allocator`, and `path_name_pair_hash_table` support deduplicated path and filename reconstruction for debug locations.
- Path helpers:
  `relative_path_prefix`, `canon_relative_path_prefix`, `canon_relative_file_name`, and `canon_file_name` normalize recorded file paths against the current working directory and cached prefixes.
- Low-level input helpers:
  `lto_tag_check_set` validates record tags,
  `lto_input_data_block` copies raw bytes,
  `lto_input_location` delegates location decoding into `data_in->location_cache`.
- Reference decoders:
  `lto_input_tree_ref`, `lto_input_var_decl_ref`, `lto_input_fn_decl_ref`, and `stream_read_tree_ref` resolve serialized indices into current decl-state streams or SSA-name tables.
- EH/CFG reconstruction:
  `lto_input_eh_catch_list`, `input_eh_region`, `input_eh_lp`, `fixup_eh_region_pointers`, `input_eh_regions`, `make_new_block`, `input_cfg`, `input_ssa_names`, and `fixup_call_stmt_edges*`.
- Function-body reconstruction:
  `input_struct_function_base`, `streamer_read_chain`, `input_function`, `input_constructor`, and `lto_read_body_or_constructor`.
- Tree materialization:
  `lto_read_tree_1`, `lto_read_tree`, `lto_input_scc`, `lto_input_tree_1`, and `lto_input_tree` rebuild cached trees, SCC batches, integer constants, and pickled-tree references.
- Section-level entry points:
  `lto_input_function_body`, `lto_input_variable_constructor`, `lto_input_toplevel_asms`, `lto_input_mode_table`, `lto_reader_init`, `lto_free_file_name_hash`, `lto_data_in_create`, and `lto_data_in_delete`.
- `dref_queue` temporarily stores decl-to-DIE fixups until prevailing trees are known.

## Control Flow
- Reader startup begins with `lto_reader_init()`, which calls `lto_streamer_init()` and initializes filename/path caches used by location streaming.
- For a function or variable body, callers provide raw section bytes to `lto_read_body_or_constructor()`. That function:
  parses the `lto_function_header`,
  computes CFG/main/string offsets,
  builds a `data_in` object around the string table,
  switches `file_data->current_decl_state` to the function's decl state,
  dispatches to `input_function()` or `input_constructor()`,
  applies cached locations,
  fixes up locally streamed structural types,
  restores the global decl state,
  destroys the `data_in` context.
- `input_function()` is the main deserializer for real function bodies. It rebuilds result/arguments/debug args/scope trees, then reconstructs struct-function data, CFG, SSA names, EH regions, basic-block statements, statement UID maps, call edges, and IPA fixups before restoring `cfun`.
- Tree input is layered:
  `lto_input_tree()` consumes any leading `LTO_trees` SCC payloads,
  registers delayed debug DIE references from `dref_queue`,
  then delegates the actual record to `lto_input_tree_1()`.
  `lto_input_tree_1()` chooses among nulls, global/SSA references, pickled-cache references, shared integer constants, or full tree materialization.
  `lto_read_tree()` allocates a tree, appends it to the reader cache, and fills bitfields/body data via `lto_read_tree_1()`.
- CFG and EH are restored in phases rather than recursively all at once. EH regions are first read with pointer fields encoded as numeric indices, then `fixup_eh_region_pointers()` patches relationships after the whole table exists.
- Mode-table input is its own section path: `lto_input_mode_table()` reads a compact encoding of supported `machine_mode` properties, reconstructs a translation table, and emits target-facing `fatal_error` diagnostics when the current target cannot represent a streamed mode.

## Dependencies
- Includes show heavy integration with GCC middle-end internals: SSA, CFG, loops, EH, debug hooks, cgraph, and tree streaming infrastructure.
- The file depends on `lto_file_decl_data` and `lto_in_decl_state` from the header for per-file and per-function declaration resolution.
- It also relies on generic streamer helpers such as `streamer_read_*`, `stream_read_tree`, `streamer_tree_cache_*`, `bp_unpack_*`, and `debug_hooks`.

## Integration Points
- Function-body integration: `lto_input_function_body()` and `lto_input_variable_constructor()` are the public entry points used when other LTO phases need to materialize IR from a stored section.
- Decl-state integration: all reference resolution goes through `file_data->current_decl_state`, so the reader must switch scopes correctly before deserializing local references.
- Symbol-table/top-level-asm integration: `lto_input_toplevel_asms()` recreates asm nodes and restores their order numbers relative to `order_base`.
- Offload integration: `lto_input_mode_table()` translates host-streamed mode descriptions into target modes for accelerator/offload compilation.
- Debug-info integration: `dref_queue` and location-cache logic delay source-location and DIE fixups until the prevailing tree nodes are known.

## Risks
- The reader is stateful and phase-sensitive. Bugs in `current_decl_state`, `cfun`, or reader-cache management can silently attach references to the wrong declarations or SSA names.
- Many structures are reconstructed in multiple passes: EH pointers, CFG edges, delayed DIE references, structural type fixups, and cached locations. Missing one fixup phase would leave partially valid IR.
- Path canonicalization and location caching are correctness-sensitive for debug info and also retain memory intentionally via `file_name_obstack`; lifetime mistakes would be hard to diagnose.
- `lto_input_mode_table()` can terminate with target-specific `fatal_error`s if the incoming mode set is unsupported. That is correct behavior, but it makes cross-target failures abrupt.
- The file contains several `gcc_assert`, `gcc_unreachable`, `internal_error`, and `fatal_error` paths, indicating the input format is assumed to be tightly trusted once version checks pass.

## Test/Build Signals
- Reader initialization and teardown are explicit through `lto_reader_init()` and `lto_free_file_name_hash()`, which are good lifecycle checkpoints for integration tests.
- Format validation signals are dense: `lto_tag_check_set`, `lto_tag_check_range`, `gcc_assert`, `gcc_unreachable`, and `internal_error` are used across tag dispatch, EH input, and decl-state lookups.
- Debug and correctness signals include delayed `debug_hooks->register_external_die()` calls, location-cache application, and call-edge fixups after statement UID restoration.
- Offload support adds build-time/runtime signals through the mode-table reader, which emits precise target-compatibility errors instead of silently degrading.
