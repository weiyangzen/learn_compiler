# Research: sources/gcc/gcc/lto-streamer-out.cc

## Purpose
`lto-streamer-out.cc` serializes GCC IR into LTO sections. It owns writer-side output-block creation, tree/reference encoding, source-location streaming, function/constructor emission, top-level asm emission, decl-state serialization, symbol-table production, LTO metadata emission, offload mode-table emission, and the high-level `lto_output()` pass entry point.

## Important APIs and Data Structures
- Output-block management:
  `create_output_block`, `destroy_output_block`, and `clear_line_info` allocate the writer buffers, caches, string table, optional CFG stream, and location-streaming state.
- Reference/index machinery:
  `lto_variably_modified_type_p`, `tree_is_indexable`, `lto_get_index`, `lto_indexable_tree_ref`, `lto_output_var_decl_ref`, `lto_output_fn_decl_ref`, and `stream_write_tree_ref` determine when trees are emitted physically versus by compact reference.
- Location streaming:
  `lto_output_location_1`, `lto_output_location`, and `lto_output_location_and_block` delta-encode file/line/column/discriminator and optionally lexical block changes.
- Tree serialization pipeline:
  `lto_is_streamable`, `lto_write_tree_1`, `lto_write_tree`, `lto_output_tree_1`, `lto_output_tree`, `hash_tree`, and helpers around local-tree handling and size accounting.
- Function/body emitters:
  `output_eh_try_list`, `output_eh_region`, `output_eh_lp`, `output_eh_regions`, `output_ssa_names`, `output_cfg`, `output_struct_function_base`, `streamer_write_chain`, `output_function`, and `output_constructor`.
- Higher-level section emitters:
  `lto_output_toplevel_asms`, `copy_function_or_variable`, `produce_lto_section`, `produce_symtab`, `produce_symtab_extension`, `lto_write_mode_table`, and `produce_asm_for_decls`.
- Output orchestration:
  `prune_offload_funcs`, `create_order_remap`, and `lto_output`.
- Shared-state emitters:
  `write_global_stream`, `write_global_references`, `lto_output_decl_state_streams`, `lto_output_decl_state_refs`, and `lto_out_decl_state_written_size`.

## Control Flow
- `lto_output()` is the top-level driver. It:
  builds a stable `order_remap`,
  prunes offload-function state,
  initializes common streamer checks,
  emits the LTO meta-section via `produce_lto_section()`,
  collects candidate symbols to stream or copy,
  sorts them to reduce section-copy seeks,
  allocates a fresh `lto_out_decl_state` per symbol,
  dispatches each symbol to `output_function()`, `output_constructor()`, or `copy_function_or_variable()`,
  records the per-symbol decl state for later decl-section emission,
  finally emits the symbol table and optional offload tables.
- `output_function()` performs the full function-body serialization pipeline:
  create output block,
  write a leading null string-table entry,
  emit `LTO_function`,
  stream result decl, arguments, debug args, lexical scope tree, and scope leaves,
  if a body exists, emit struct-function data, CFG, SSA names, EH regions, and every basic block, then terminate with `LTO_null`,
  package the accumulated streams into the symbol section with `produce_symbol_asm()`,
  destroy the block.
- `output_constructor()` is the simpler variable-initializer path: stream `DECL_INITIAL`, then package the section.
- `copy_function_or_variable()` is a fast path for already-serialized bodies. It copies raw section bytes from an existing `lto_file_decl_data`, then mirrors the input decl-state vectors into the active output decl state so indices stay aligned.
- `produce_asm_for_decls()` runs after body serialization. It writes the global decl streams, appends every recorded function decl state, emits the decl-state reference table and buffered streams, optionally emits the linker-facing symbol table plus extension, writes command-line options, cleans up per-function decl states, and writes the offload mode table when requested.
- Mode-table output is intentionally late. `lto_write_mode_table()` packs only the used `machine_mode` descriptions, includes supporting inner modes first, and serializes the names/format data needed by offload readers.

## Dependencies
- Includes cover generic IR, SSA, EH, alias/layout details, cgraph/lto symtab, offload support, debug filename remapping, and output helpers.
- The file depends heavily on the shared header types `output_block`, `lto_out_decl_state`, `lto_tree_ref_encoder`, and `lto_file_decl_data`.
- It uses generic streaming helpers (`streamer_write_*`, `bp_pack_*`, `streamer_tree_cache_*`) and many global compiler flags (`flag_wpa`, `flag_checking`, `flag_generate_lto`, `flag_fat_lto_objects`, `flag_incremental_link`, `in_lto_p`).

## Integration Points
- Hook integration: `lto_output_tree`, `lto_output_location`, and `lto_output_location_and_block` are the writer callbacks installed by `lto_streamer_hooks_init()`.
- Section integration: every emitted body, decl stream, mode table, symbol table, and metadata section is built through `lto_begin_section`, `lto_write_data`, `lto_write_stream`, and `lto_end_section`.
- Symtab integration: `lto_output()` consumes `lto_symtab_encoder_t`, while `produce_symtab()` and `produce_symtab_extension()` expose linker-facing symbol metadata.
- Incremental/WPA integration: `copy_function_or_variable()` preserves raw bytecode and decl-state indices, avoiding unnecessary deserialization and helping incremental LTO stability.
- Debug/offload integration: location streaming cooperates with filename remapping and source-PWD emission; mode-table output and offload-table emission support accelerator builds.

## Risks
- The writer maintains several parallel numbering systems: tree-cache slots, decl-stream indices, SSA versions, order remaps, symbol orders, and section-local string indices. Any divergence will corrupt later deserialization.
- `copy_function_or_variable()` is efficient but brittle: it assumes the incoming raw section and copied decl-state vectors remain index-compatible with the output context.
- Location streaming is delta-based and stateful. Incorrect resets or block tracking would produce misleading debug locations rather than obvious hard failures.
- `produce_asm_for_decls()` depends on all per-function decl states having been recorded correctly before cleanup. If one symbol path forgets to record state, later readers will fail resolving references.
- Sorting and stable section naming are tied to incremental-LTO behavior. Changes that seem cosmetic can perturb byte-for-byte output stability.

## Test/Build Signals
- The file is rich in internal verification: `gcc_assert`, `gcc_checking_assert`, `gcc_unreachable`, and explicit bitmap-based duplicate checks under `flag_checking`.
- `streamer_dump_file` tracing exists across output-block creation, index assignment, body streaming, and decl-stream emission, which provides strong debugging visibility.
- `produce_lto_section()` embeds version/compression/small-object metadata into a fixed-size header, while `produce_symtab_extension()` emits an explicit extension version byte.
- Offload mode serialization is guarded by `lto_output_init_mode_table()` and the late `lto_write_mode_table()` pass, which are clear build signals that target-mode compatibility is part of the serialized contract.
