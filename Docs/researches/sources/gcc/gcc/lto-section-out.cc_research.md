# Research: sources/gcc/gcc/lto-section-out.cc

## Purpose
`lto-section-out.cc` is the generic output side of GCC's LTO section layer. It opens and closes LTO sections, optionally compresses outgoing bytes, flushes output streams, and manages `lto_out_decl_state` objects that track declaration references during serialization.

## Important APIs/Data Structures
- Section I/O: `lto_begin_section`, `lto_end_section`, `lto_write_data`, `lto_write_raw_data`, `lto_write_stream`.
- Simple-block helpers: `lto_create_simple_output_block`, `lto_destroy_simple_output_block`.
- Decl-state management: `lto_new_out_decl_state`, `lto_delete_out_decl_state`, `lto_get_out_decl_state`, `lto_push_out_decl_state`, `lto_pop_out_decl_state`, `lto_record_function_out_decl_state`.
- Global/stack state: `compression_stream`, `decl_state_stack`, and `lto_function_decl_states`.
- Uses `struct lto_simple_output_block`, `struct lto_output_stream`, and `struct lto_simple_header` as the main writer-side payload containers.

## Control Flow
Writers start a section with `lto_begin_section`, which delegates the actual section switch to `lang_hooks.lto.begin_section` and optionally creates a compression stream unless WPA mode disabled compression. Subsequent calls to `lto_write_data` either push bytes through the active compressor or hand them straight to `lang_hooks.lto.append_data`; `lto_write_raw_data` always bypasses compression.

`lto_write_stream` drains a linked list of exponentially growing stream blocks, appending each block's occupied bytes and freeing the block as it goes. For IPA summary writers, `lto_create_simple_output_block` allocates a container holding the current decl state and a fresh main stream, while `lto_destroy_simple_output_block` computes the section name, writes a simple header with the stream size, flushes the stream, closes the section, and frees the wrapper.

The second half of the file manages declaration-stream state. `lto_new_out_decl_state` initializes per-stream tree reference encoders and defaults compression based on `flag_wpa`; `lto_record_function_out_decl_state` strips hash tables to save memory and records the state object for later per-function decl-directory generation.

## Dependencies
- Language hooks from `langhooks.h` provide the concrete object-writer callbacks.
- Compression support comes from `lto-compress.h`.
- Stream and tree-reference encoder types come from the wider data-streamer/LTO infrastructure.
- Optional debug output uses `streamer_dump_file` and dump flags.

## Integration Points
- All LTO writers, including cgraph and options emitters, depend on these helpers to serialize bytes into object sections.
- The current out-decl state is treated as ambient context, so higher-level streamers push/pop states around nested serialization work.
- `lang_hooks.lto.*` is the backend-specific integration seam that actually maps these writes into assembler/object-file output.

## Risks
- `compression_stream` is global within the translation unit, so mismatched `lto_begin_section`/`lto_end_section` calls would corrupt subsequent output.
- `lto_write_stream` frees blocks as it flushes them; callers must treat the stream as consumed after writing.
- Decl-state stack discipline matters because the current state is retrieved implicitly by later writers.

## Test/Build Signals
- Dump output can confirm whether sections were created compressed or uncompressed and, when addresses are allowed, which section names were used.
- Successful downstream deserialization of simple sections is the strongest signal that headers and byte counts were emitted correctly.
- There are few local assertions, so most failures surface later as unreadable or malformed LTO sections.
