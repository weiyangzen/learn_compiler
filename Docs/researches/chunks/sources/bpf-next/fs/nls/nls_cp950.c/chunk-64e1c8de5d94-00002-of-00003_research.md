## `sources/bpf-next/fs/nls/nls_cp950.c`

This chunk is a generated-style Unicode-to-CP950 mapping table for the Linux NLS layer. It contains `static const unsigned char` arrays named by Unicode high byte, such as `u2c_54`, `u2c_55`, through the visible `u2c_92` region, with each table holding 512 bytes: 256 two-byte CP950 results indexed by the Unicode low byte.

Important symbols are the `u2c_XX` arrays. Each pair maps one Unicode code point `U+XXYY` to a CP950 byte pair; for example, an entry in `u2c_54` at low-byte offset comments like `/* 0x00-0x03 */` corresponds to code points in the `U+5400` range. `0x00, 0x00` marks an unmapped code point. The mapping values are mostly Big5/CP950 lead/trail pairs such as `0xA6, 0x53`, `0xD4, 0xA1`, or `0xF9, ...`.

There is no executable logic, build option, or external dependency visible in this chunk. The arrays are file-local via `static const`, so they are implementation data rather than exported ABI symbols. Their integration role is as dense lookup data for conversion routines elsewhere in the same source file, not visible here, likely converting Unicode characters into CP950 bytes for filesystem charset handling.

Risks are mostly data integrity risks: off-by-one placement, malformed pair ordering, accidental edits to `0x00, 0x00` holes, or wrong table size would silently corrupt character conversion. Since this chunk begins in the middle of a prior table and ends at a truncated declaration, syntax completeness and actual lookup indexing cannot be verified from this view. Behavior changes here could affect filename encoding/decoding compatibility for users relying on CP950.

Study notes: read each table as `u2c_<unicode high byte>[low_byte * 2]`. The comments label low-byte ranges, not CP950 byte ranges. Large all-zero spans are intentional unmapped Unicode ranges. Treat this as generated reference data; manual edits should be validated against an authoritative CP950 mapping and round-trip tests.
