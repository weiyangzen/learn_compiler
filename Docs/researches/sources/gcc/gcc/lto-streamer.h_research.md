# Research: sources/gcc/gcc/lto-streamer.h

## Purpose
`lto-streamer.h` is the shared contract for GCC's LTO bytecode streaming layer. It defines the serialized tag space, section taxonomy, per-file/per-function state containers, in-memory stream buffers, and the public reader/writer entry points used by `lto-streamer-in.cc`, `lto-streamer-out.cc`, and `lto-streamer.cc`. The file also documents the expected layout of streamed function bodies, including headers, declaration/type tables, CFG payload, GIMPLE payload, and string tables.

## Important APIs and Data Structures
- `enum LTO_tags` assigns on-disk record tags for nulls, cached-tree references, global/SSA references, SCC payloads, tree codes, gimple codes, CFG markers, EH records, and function bodies. Inline helpers such as `lto_tag_is_tree_code_p`, `lto_tree_code_to_tag`, and `lto_tag_check` are built around this enum.
- `enum lto_section_type` names the ELF-level sections used by LTO, including declarations, function bodies, symbol tables, options, mode tables, and many IPA summary sections.
- `class lto_location_cache` batches source-location reconstruction on input. Its `input_location*`, `apply_location_cache`, `accept_location_cache`, and `revert_location_cache` methods form the reader-side location protocol.
- `class lto_input_block` is the lightweight cursor over serialized bytes. It carries the raw data pointer, current offset, length, and `lto_file_decl_data` owner.
- Header structs `lto_section`, `lto_simple_header`, `lto_simple_header_with_strings`, `lto_function_header`, and `lto_decl_header` define the fixed prefixes of serialized sections. `lto_section` also stores versioning and compression metadata.
- `struct lto_stats_d` is the shared accounting object for input/output counts, per-section sizes, compression statistics, and object counts.
- `struct lto_tree_ref_encoder` is the core indexer for mapping `tree` nodes to compact integer references and back.
- `struct lto_in_decl_state` and `struct lto_out_decl_state` hold per-scope declaration/type streams. These are the key bridge between global declarations, function-local declarations, and serialized references.
- `struct lto_file_decl_data` is the main per-object-file context. It tracks current/global decl states, symbol encoders, section lookup tables, rename tables, linker resolutions, mode translation data, and file/order metadata.
- `struct lto_output_stream`, `lto_simple_output_block`, and `output_block` define the writer-side buffering model, including separate main/string/CFG streams and a writer cache.
- `class data_in` is the reader-side aggregate for string tables, linker resolutions, tree cache, and location cache.

## Control Flow
- The file itself is declarative, but its comments define the high-level streaming order for function bodies: header, declaration/type tables, label names, SSA names, CFG, local decl indices, local/body GIMPLE, then strings.
- Public entry points establish the intended lifecycle:
  `lto_streamer_init`/`lto_streamer_hooks_init` for setup,
  `lto_reader_init` plus `lto_data_in_create` for input,
  `create_output_block` plus `lto_begin_section`/`lto_write_*` for output,
  `produce_asm`, `lto_output`, and `produce_asm_for_decls` for final emission.
- The header also separates the reader and writer surfaces cleanly: tree/materialization APIs (`lto_input_tree`, `lto_input_tree_ref`, `stream_read_tree_ref`) versus serialization APIs (`lto_output_tree`, `stream_write_tree_ref`, `lto_output_decl_state_*`).

## Dependencies
- Direct includes are `plugin-api.h`, `gcov-io.h`, `diagnostic.h`, and `version.h`.
- Nearly every type in the API assumes GCC internal types from other translation units, especially `tree`, `gimple`, `symtab_node`, `cgraph_node`, `bitpack_d`, `htab_t`, and `vec<>`.
- Compression support is abstracted by `enum lto_compression`; actual writer/reader choices are implemented elsewhere.

## Integration Points
- Reader integration: section readers call `lto_create_simple_input_block`, use `lto_get_section_data`/`lto_get_summary_section_data`, populate `data_in`, then reconstruct trees, CFGs, and decl states.
- Writer integration: LTO passes allocate `output_block`s, stream trees and references, emit sections with `lto_begin_section`/`lto_end_section`, and record function-specific decl states for later decl-section emission.
- Symbol-table integration is explicit through `lto_symtab_encoder_*`, `output_symtab`, and `input_symtab`.
- Offload/mode-table integration is exposed through `lto_stream_offload_p`, `output_offload_tables`, `input_offload_tables`, and `lto_output_init_mode_table`.

## Risks
- The tag and section enums are wire-format contracts. Reordering or adding values without synchronized reader/writer updates would corrupt compatibility.
- `lto_file_decl_data`, `lto_in_decl_state`, and `lto_out_decl_state` mix ownership, caching, and per-scope state. Bugs in state switching can mis-resolve declaration references across global/function scopes.
- `lto_location_cache::current_cache` is effectively singleton state. That simplifies linemap ordering, but it also creates hidden sequencing constraints.
- Multiple APIs expose raw sizes, offsets, and integer indices. Overflow, stale indices, or version mismatches would fail late and often inside deserialization.

## Test/Build Signals
- `STATIC_ASSERT (sizeof (lto_section) == 8)` is a strong build-time ABI guard for the meta-section header.
- Version checking is part of the public contract through `LTO_major_version`, `LTO_minor_version`, and `lto_check_version`.
- Inline validation helpers (`lto_tag_check`, `lto_tag_check_range`) show that runtime format validation is expected throughout the reader.
- The exposed `lto_stats` counters and `streamer_dump_file` hook indicate that the subsystem expects instrumentation and post-run diagnostics rather than only unit-style tests.
