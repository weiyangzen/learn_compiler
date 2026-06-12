# Research: sources/gcc/gcc/data-streamer-in.cc

## Purpose
`data-streamer-in.cc` implements generic deserialization helpers used by GCC's bytecode/LTO readers. It restores indexed strings, variable-length integers, wide integers, floating-point values, poly-int values, gcov counts, and `value_range` objects from serialized input blocks.

## Important APIs/data structures
- `string_for_index(data_in*, unsigned, unsigned*)`: internal helper resolving an index into `data_in->strings` and returning the string pointer plus stored length.
- Public string readers: `streamer_read_indexed_string`, `streamer_read_string`, `bp_unpack_indexed_string`, and `bp_unpack_string`.
- Integer readers: `streamer_read_uhwi` for unsigned LEB-style values and `streamer_read_hwi` for signed varints.
- Higher-level numeric readers: `streamer_read_poly_uint64`, `streamer_read_poly_int64`, `streamer_read_gcov_count`, `streamer_read_real_value`, `streamer_read_wide_int`, and `streamer_read_widest_int`.
- `streamer_read_value_range`: reconstructs GCC range-analysis objects (`irange`, `frange`, `prange`) from the stream.
- Core stream types come from `data-streamer.h`: `data_in`, `lto_input_block`, and `bitpack_d`.

## Control flow
String restoration starts with `string_for_index`. A zero location means null/empty. Otherwise it constructs a temporary `lto_input_block` over the string table at `loc - 1`, reads the encoded length with `streamer_read_uhwi`, bounds-checks that the bytes fit in `data_in->strings_len`, and returns a pointer into the string table.

`streamer_read_uhwi` is the primitive unsigned decoder. It reads one byte, checks the high continuation bit, then continues shifting in 7-bit payload chunks until the terminator byte arrives. It updates `ib->p` only once at the end and checks for section overrun after the fact for speed. `streamer_read_hwi` performs the analogous signed decode and applies sign extension from the final byte.

Higher-level readers compose these primitives. `streamer_read_poly_*` use `poly_int_read_common`, `streamer_read_real_value` unpacks a bitpack into `REAL_VALUE_TYPE`, and `streamer_read_wide_int`/`streamer_read_widest_int` read precision, element count, and coefficient array before constructing the result object.

`streamer_read_value_range` is the most structured path. It reads the range kind and associated tree type, initializes the destination `value_range` to the appropriate subclass, then branches:
- `irange`: read N interval pairs, union them into the result, then restore bitmask value/mask.
- `frange`: read NaN state bits and either mark the range as NaN-only or read lower/upper `REAL_VALUE_TYPE` bounds.
- `prange`: read lower/upper `wide_int` bounds plus bitmask data.
If no supported subtype matches, it calls `gcc_unreachable()`.

## Dependencies
- GCC core and LTO streaming headers: `backend.h`, `tree.h`, `gimple.h`, `cgraph.h`, `data-streamer.h`, `streamer-hooks.h`.
- Range-analysis support from `value-range.h`.
- Memory helpers/macros such as `XALLOCAVEC`, `UNLIKELY`, and `internal_error` from the GCC runtime environment.

## Integration points
- Used by GCC's LTO/bytecode readers; this is infrastructure rather than D-specific logic.
- `stream_read_tree` and `streamer_read_value_range` connect deserialization to tree reconstruction and range propagation state.
- The string-table format and varint encoding must match the corresponding writer side exactly.

## Risks
- This code trusts serialized structure heavily; malformed streams are handled mostly with `internal_error`, `lto_section_overrun`, or `gcc_unreachable`, so corruption often becomes a hard compiler failure.
- `streamer_read_uhwi` optimizes by deferring bounds checks until after the loop, which is efficient but makes correctness depend on careful pointer arithmetic.
- `streamer_read_value_range` is tightly coupled to the set of supported range subclasses and their on-stream encoding; range format evolution requires lockstep updates.
- Returning raw pointers into the string table is efficient but means caller lifetimes are tied to the owning `data_in` buffer.

## Test/build signals
- Exercised by LTO/streaming tests, especially those involving serialized trees, value ranges, and profile counts.
- Failures surface as ICEs while reading LTO objects, corrupt reconstructed trees/ranges, or internal errors about string-table and section overruns.
- Good coverage includes round-tripping strings, signed/unsigned boundary values, wide/poly ints, NaN-containing float ranges, and pointer ranges through the writer/reader pipeline.
