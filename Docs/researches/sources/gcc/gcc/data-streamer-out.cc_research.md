# Research: sources/gcc/gcc/data-streamer-out.cc

## Purpose
`data-streamer-out.cc` implements the write side of GCC's generic streaming layer for LTO and related serialized compiler data. It owns byte/block allocation for `lto_output_stream`, string-table deduplication for `output_block`, and serializers for common scalar and range-like payloads such as `HOST_WIDE_INT`, `wide_int`, `REAL_VALUE_TYPE`, `gcov_type`, `poly_int`, and `vrange`.

## Important APIs/data structures
- `lto_append_block(lto_output_stream *)`: grows the linked list of backing blocks, doubling block size after the first allocation.
- `streamer_write_*` family: writes scalar values or structured values into either `output_block::main_stream` or a supplied `lto_output_stream`.
- `streamer_string_index(...)`: internal string-table intern routine keyed by `string_slot` in `output_block::string_hash_table`.
- `bp_pack_string*` helpers: encode string-table indices into a `bitpack_d`.
- `output_block`: integration object that provides `main_stream`, `string_stream`, string hash table, and obstack storage.
- `lto_output_stream`: append-only stream with `first_block`, `current_block`, `current_pointer`, `left_in_block`, `block_size`, and `total_size`.

## Control flow
Block-backed streaming starts in `lto_append_block`, which either allocates the first block or chains a larger successor block from the previous one, then resets stream cursors to the payload area after the embedded next-pointer header. Higher-level writers call into stream-specific primitives:
- String writers first intern content through `streamer_string_index`, which inserts new strings into the string stream as `len + bytes` and returns a 1-based index. Repeated strings reuse prior offsets.
- Integer writers (`streamer_write_uhwi_stream`, `streamer_write_hwi_stream`) emit variable-length encodings, handling block boundaries explicitly when the current block runs out of space.
- Raw bytes use `streamer_write_data_stream`, copying across blocks until `len` is exhausted.
- Structured writers serialize field-by-field: `streamer_write_real_value` bit-packs floating metadata, `streamer_write_wide_int`/`streamer_write_widest_int` emit precision plus limbs, and `streamer_write_vrange` branches by dynamic range kind (`irange`, `frange`, `prange`) and streams their bounds, masks, and NaN metadata.

## Dependencies
- Includes `data-streamer.h` for the shared streaming API and `bitpack_d` helpers.
- Depends on GCC core types from `backend.h`, `tree.h`, `gimple.h`, `cgraph.h`.
- Uses `value-range.h` and `streamer-hooks.h` for `vrange` inspection and tree streaming.
- Relies on allocator helpers (`xmalloc`, obstacks, `XOBNEW`) and assertions from GCC runtime headers.

## Integration points
- This is the outbound half of the `data-streamer` subsystem; read-side symmetry is declared in `data-streamer.h` and implemented elsewhere.
- LTO and streamer clients use these functions when persisting IL metadata, value ranges, strings, and integer payloads into object-file sections.
- `stream_write_tree` calls tie the module into GCC's tree streaming hooks.
- `NUM_POLY_INT_COEFFS` handling aligns with `data-streamer.cc` and `data-streamer.h` support for host/accelerator coefficient counts.

## Risks
- Stream format compatibility is fragile: integer encodings, 1-based string indices, and `vrange` layout must stay in lock-step with readers.
- Block growth doubles allocation size; malformed or unexpectedly large payloads can amplify memory use quickly.
- `streamer_write_gcov_count_stream` asserts `gcov_type` fits `HOST_WIDE_INT`, so target/host mismatches would fail hard.
- `streamer_write_vrange` assumes non-undefined ranges and exhaustive kind coverage; unsupported subclasses hit `gcc_unreachable()`.

## Test/build signals
- There are no local selftests in this file.
- Build-time signals are strong assertions: `gcc_checking_assert`, `gcc_assert`, and `gcc_unreachable`.
- Integration is validated indirectly by LTO/streamer round-trip tests and any build that exercises value-range or wide-int serialization paths.
