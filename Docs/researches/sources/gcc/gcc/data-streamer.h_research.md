# Research: sources/gcc/gcc/data-streamer.h

## Purpose
`data-streamer.h` is the shared interface and inline utility layer for GCC's generic binary streaming subsystem. It defines the bit-packing cursor, declares read/write entry points, and provides inline helpers for packing fixed-width values, range-checked integers, enums, records, and `poly_int` data.

## Important APIs/data structures
- `bitpack_d`: compact state object with `pos`, `word`, and opaque `stream` pointer for either `lto_output_stream` or `lto_input_block`.
- `bitpack_create`, `streamer_write_bitpack`, `streamer_read_bitpack`: begin/end bit-packed IO.
- `bp_pack_value`, `bp_unpack_value`: fixed-width bit packing into machine-word chunks.
- `bp_pack_poly_value`, `bp_unpack_poly_value`, `poly_int_read_common`: `poly_int` helpers with host/accelerator compatibility logic.
- `streamer_write_char_stream`, `streamer_read_uchar`: byte-level primitives used by higher-level streamers.
- `streamer_write_hwi_in_range` / `streamer_read_hwi_in_range` and `bp_pack_int_in_range` / `bp_unpack_int_in_range`: validated compact encodings for bounded integer domains.
- Macros `streamer_write_enum`, `streamer_read_enum`, `bp_pack_enum`, `bp_unpack_enum`, plus record helpers for `LTO_tags`.

## Control flow
The header's inline logic centers on `bitpack_d`. Writers accumulate payload bits into `bp.word` until the current machine-word bucket fills, then flush that word through `streamer_write_uhwi_stream`. Readers consume bits from `bp.word` until exhausted, then fetch the next encoded word via `streamer_read_uhwi`. This keeps bit-level packing decoupled from the higher-level stream transport.

The `poly_int_read_common` template is the most consequential control path. It reads up to `host_num_poly_int_coeffs` coefficients for accelerator builds, zero-fills missing trailing coefficients when the sender used fewer than the local build, and fatally errors if extra streamed coefficients past local `NUM_POLY_INT_COEFFS` are nonzero. Range-checked integer helpers compute the bit width from `floor_log2(range)` and validate both compile-time assumptions and decoded runtime values before returning.

## Dependencies
- Includes `lto-streamer.h`, which contributes `lto_output_stream`, `lto_input_block`, `output_block`, `LTO_tags`, and error helpers.
- Uses GCC numeric/container types such as `HOST_WIDE_INT`, `wide_int`, `poly_int`, `gcov_type`, `value_range`, and `REAL_VALUE_TYPE`.
- Expects reader implementations from `data-streamer-in.cc` and writer implementations from `data-streamer-out.cc`.

## Integration points
- This header is the contract between streaming writers and readers across LTO/object serialization code.
- `streamer_write_record_start` and `streamer_read_record_start` couple the helpers to the LTO tagged-record format.
- The inline byte and bit primitives are designed to be widely embedded in GCC middle-end code that needs compact, portable persistence.

## Risks
- `bp_pack_value` and `bp_unpack_value` are sensitive to exact bit widths and host word size assumptions; misuse can desynchronize the stream.
- `bp_unpack_int_in_range` appears to compare the raw unpacked value against `min/max` without adding back `min`, so callers rely on ranges starting at zero or on external invariants; this is worth scrutiny as a potential correctness hazard.
- The `void *stream` field trades type safety for reuse across input/output modes.
- Stream compatibility depends on inline definitions staying synchronized across all users.

## Test/build signals
- Assertions (`gcc_checking_assert`, `gcc_assert`) guard range assumptions and coefficient-count invariants.
- `fatal_error` and `lto_value_range_error` provide strong runtime diagnostics for malformed streams.
- The header has no dedicated tests; validation comes from LTO streaming round trips and builds that exercise offloading plus `poly_int` transport.
