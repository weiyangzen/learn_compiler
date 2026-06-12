# Chunk Research: chunk_ba2e398f9c5c_0002

Source: `sources/linux/sound/pci/nm256/nm256_coef.c`, lines 3916-4608.

## Scope

This chunk covers the tail of `static const char coefficients[NM_TOTAL_COEFF_COUNT * 4]` and the full declaration of `static const u16 coefficient_sizes[8 * 2]`.

The coefficient array is declared near the top of the file with `NM_TOTAL_COEFF_COUNT` set to `0x3158`, so the expected coefficient payload is `0x3158 * 4 == 50528` bytes. Lines 3916-4599 contain the final 7507 byte literals of that payload, starting after 43021 earlier coefficient bytes and ending at the array terminator. Lines 4601-4607 then define the 16-entry size table used to partition the byte blob into playback and capture coefficient entries.

## APIs And Data Contracts

- `coefficients` is a file-local `static const char` byte array. It is not an API by itself, but because `nm256.c` directly includes `nm256_coef.c`, the array is visible to the coefficient loader functions in that translation unit.
- The byte literals are stored as raw `char` values, not `u8`. Many literals are greater than `0x7f`; users copy them as bytes with `snd_nm256_write_buffer()`, so signedness should not matter as long as the data is treated byte-wise.
- `coefficient_sizes[8 * 2]` is the explicit index table for slicing `coefficients`. The first 8 entries are playback sizes, and the second 8 are capture sizes.
- The size table values are:
  - Playback: `0x00C0`, `0x5000`, `0x0060`, `0x2800`, `0x0040`, `0x0060`, `0x1400`, `0x0000`.
  - Capture: `0x0020`, `0x1260`, `0x0020`, `0x1260`, `0x0000`, `0x0040`, `0x1260`, `0x0000`.
- These sizes sum to 50528 bytes, matching `NM_TOTAL_COEFF_COUNT * 4`.

## Logical Coefficient Coverage

Using the size table declared at the end of this chunk, the line range covers byte offsets 43021-50527 of `coefficients`.

- It begins in coefficient entry 11, which is capture table entry 3. That entry spans offsets 41056-45759, so this chunk only contains its final 2739 bytes.
- It then contains zero-sized coefficient entry 12 implicitly at offset 45760.
- It contains coefficient entry 13, capture table entry 5, spanning offsets 45760-45823.
- It contains coefficient entry 14, capture table entry 6, spanning offsets 45824-50527.
- It ends immediately before zero-sized coefficient entry 15, whose logical start is offset 50528.

The first byte in this chunk is therefore not a standalone semantic boundary. It is a continuation of a coefficient entry that started in an earlier chunk.

## Control Flow

There is no executable control flow inside this chunk. Runtime control flow is imposed by consumers in `nm256.c`:

- `snd_nm256_get_start_offset(which)` walks `coefficient_sizes` and sums earlier entries to compute the byte offset into `coefficients`.
- `snd_nm256_load_one_coefficient()` copies `coefficient_sizes[which]` bytes from `coefficients + offset` into the chip coefficient buffer, then writes start and end addresses to the hardware coefficient registers.
- `snd_nm256_load_coefficient()` maps a PCM rate index to a playback coefficient entry `0-7` or capture coefficient entry `8-15`; capture indexes are selected by adding 8.
- `snd_nm256_set_format()` chooses the coefficient index from the fixed sample-rate list `8000, 11025, 16000, 22050, 24000, 32000, 44100, 48000`.

For this chunk specifically, the relevant runtime entries are capture indexes 11, 13, and 14. Index 12 is valid but has size zero.

## State And Dependencies

- The data depends on `NM_TOTAL_COEFF_COUNT` matching the literal count in the initializer. This chunk completes that invariant.
- The table depends on the consumer convention that playback entries precede capture entries and that each stream has exactly 8 rate slots.
- The zero-sized entries rely on consumers tolerating size `0`. `snd_nm256_load_one_coefficient()` still writes coefficient register pointers even for a zero-sized entry, and for playback it decrements `size`; this chunk's zero-sized entries are capture-side, but the general behavior is a cross-file risk.
- The data is loaded either through per-stream coefficient buffers (`chip->coeff_buf`) or through a cached full coefficient buffer (`chip->all_coeff_buf`) depending on `chip->use_cache`.
- Hardware-facing dependencies include `NM_COEFF_START_OFFSET`, stream register offsets, and `snd_nm256_write_buffer()` / `snd_nm256_writel()` in `nm256.c`.

## Risks

- A single byte insertion, deletion, or typo in the coefficient literals can shift every later coefficient boundary. Since this chunk contains the final bytes and the size table, count drift would likely break capture coefficients for multiple rates.
- The chunk starts mid-entry and likely mid-pair with the previous line range, so reviewing it in isolation cannot validate local numeric alignment of 16-bit DSP coefficients.
- `coefficients` is typed as `char`; although current use copies raw bytes, any future arithmetic or comparison on these values could be affected by implementation-defined signedness.
- The size table is the only structure describing the blob. There are no per-entry named constants, checksums, or compile-time assertions tying `ARRAY_SIZE(coefficients)` to the sum of `coefficient_sizes`.
- Zero-sized coefficient entries may be intentional unsupported-rate placeholders, but the loader does not document their semantic meaning. If a zero-sized capture entry is selected, hardware register programming behavior depends on the broader driver and device expectations.

## Unresolved Cross-Chunk References

- The beginning of coefficient entry 11 is in an earlier chunk, so the complete bytes for capture rate slot 3 must be validated across the 41056-45759 byte range.
- The declaration of `coefficients` and most of its initializer are outside this chunk; only whole-file counting confirms that this tail completes the expected 50528 bytes.
- The hardware meaning of the coefficient values is not derivable from this chunk. The comments in `nm256.c` label the coefficient handlers as magic, suggesting the values are vendor/device-specific filter or DSP programming data.
- The runtime behavior for zero-sized entries should be reviewed with the loader code and any surrounding rate constraints before assuming those entries are unreachable.
