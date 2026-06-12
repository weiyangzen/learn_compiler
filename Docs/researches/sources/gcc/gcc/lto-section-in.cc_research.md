# Research: sources/gcc/gcc/lto-section-in.cc

## Purpose
`lto-section-in.cc` is the generic input side of GCC's LTO section layer. It names sections, installs front-end hooks for retrieving raw section bytes, inflates compressed payloads, constructs simple input blocks, and maintains ancillary structures such as declaration-renaming tables and per-function in-decl state.

## Important APIs/Data Structures
- `const char *lto_section_name[LTO_N_SECTION_TYPES]`: canonical names for each LTO section kind.
- Hook installation and access: `lto_set_in_hooks`, `lto_get_file_decl_data`, and the static function pointers `get_section_f` / `free_section_f`.
- Section access API: `lto_get_section_data`, `lto_get_summary_section_data`, `lto_get_raw_section_data`, `lto_free_section_data`, `lto_free_raw_section_data`.
- Simple-block helpers: `lto_create_simple_input_block`, `lto_destroy_simple_input_block`.
- Buffering helpers: `struct lto_buffer`, `lto_append_data`, and `struct lto_data_header`, which prefixes uncompressed buffers with the original compressed pointer/length for later release.
- Renaming support: `lto_create_renaming_table`, `lto_record_renamed_decl`, `lto_get_decl_name_mapping`.
- Decl-state support: `lto_new_in_decl_state`, `lto_delete_in_decl_state`, `lto_get_function_in_decl_state`, `lto_free_function_in_decl_state`, `lto_free_function_in_decl_state_for_node`.
- Error helpers: `lto_section_overrun`, `lto_value_range_error`.

## Control Flow
The LTO front end first installs section access hooks with `lto_set_in_hooks`. Readers then call `lto_get_section_data`, which fetches raw bytes via `get_section_f`, records section-size statistics, and usually decompresses the payload unless the caller is in a special LTRANS case or the section type is `LTO_section_lto`. Decompression routes through `lto-start_uncompression`/`lto_end_uncompression`, accumulating output into an owned buffer whose prefix stores the original raw allocation metadata.

For simple sections, `lto_create_simple_input_block` wraps the main payload portion after the `lto_simple_header` in an `lto_input_block`, and `lto_destroy_simple_input_block` later frees both the block and the mapped section bytes. The rest of the file provides support services: renaming tables map collision-renamed static declarations back to original names, and in-decl state tables let readers look up or free declaration-stream state tied to a function node.

## Dependencies
- Generic LTO streamer types from `lto-streamer.h`.
- Compression support from `lto-compress.h`.
- GCC symtab/tree/gimple core headers because the section layer is used by many IPA and tree readers.
- Hash-table utilities (`htab_t`) and GCC garbage-collected allocation helpers for decl-state objects.

## Integration Points
- All higher-level LTO readers, including cgraph and summary readers, depend on this file for safe section access and lifetime management.
- The front end or object-reader implementation provides `get_section_f` and `free_section_f`; this file is the adapter between those raw hooks and the richer decompressed view used by IPA passes.
- Renaming and decl-state utilities are used by declaration/body deserializers elsewhere in the LTO subsystem.

## Risks
- Ownership is intentionally non-obvious: decompressed buffers contain a hidden header so `lto_free_section_data` can free both the wrapper allocation and the underlying raw section. Any caller that bypasses the paired free path can leak or misfree memory.
- Decompression policy differs in LTRANS versus regular LTO, and `LTO_section_lto` is exempted. That conditional behavior is correctness-sensitive.
- Since the section-name table must match `enum lto_section_type`, enum drift elsewhere would silently desynchronize readers and writers.

## Test/Build Signals
- Explicit fatal signals exist for section overruns and out-of-range decoded values.
- Successful round-trip reading of simple sections and correct reclamation of buffers are indirect validation signals used by every higher-level LTO reader.
- Section-size accounting through `lto_stats.section_size[...]` is also a useful runtime sanity signal when debugging malformed objects.
