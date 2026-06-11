# Research: sources/bpf-next/drivers/block/drbd/drbd_vli.h

Source group: `group-001064-c1d30cd41786`
Grouped report: `Docs/researches/groups/group-001064-c1d30cd41786_research.md`

## `sources/bpf-next/drivers/block/drbd/drbd_vli.h`
- Purpose: header-only implementation of DRBD’s variable-length integer and bitstream utilities, used for compressed bitmap/run-length encoding.
- Important symbols:
  - Encoding table macro `VLI_L_1_1()` describing prefix/data-bit levels.
  - VLI primitives: `vli_decode_bits()`, `__vli_encode_bits()`, `vli_encode_bits()`.
  - Bitstream types/helpers: `struct bitstream_cursor`, `struct bitstream`, `bitstream_cursor_reset()`, `bitstream_cursor_advance()`, `bitstream_init()`, `bitstream_rewind()`, `bitstream_put_bits()`, `bitstream_get_bits()`.
- Dependencies/configuration: kernel integer/error helpers (`u64`, `u8`, `EINVAL`, `ENOBUFS`, `EOVERFLOW`), endian conversion via `le64_to_cpu`, and `memcpy`/`memset`. The encoding assumes little-endian bitstream order at the protocol level, independent of host CPU endianness.
- Integration role: provides the low-level codec for compact bitmap transfer, especially useful for large sparse/incompressible replication bitmaps.
- Risks:
  - Bit-level code is subtle: cursor math, padding handling, and mixed byte/bit alignment are easy to get wrong.
  - `vli_decode_bits()` `BUG()`s on malformed table assumptions rather than returning an error.
  - `bitstream_get_bits()` may return fewer bits than requested near end-of-stream; callers must handle partial reads correctly.
- Study notes: read the big comment block first; it explains why DRBD chose this specific prefix code. The actual table is generated via `LEVEL(...)` expansions, so understanding the macro pattern is key.
