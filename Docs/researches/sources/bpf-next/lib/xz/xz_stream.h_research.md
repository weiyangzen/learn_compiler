# Research: sources/bpf-next/lib/xz/xz_stream.h

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_stream.h`
- Purpose: shared `.xz` container definitions and check/VLI constants.
- Important symbols: `STREAM_HEADER_SIZE`, `HEADER_MAGIC`, `FOOTER_MAGIC`, `vli_type`, `VLI_MAX`, `VLI_UNKNOWN`, `VLI_BYTES_MAX`, `enum xz_check`, `XZ_CHECK_MAX`. Also conditionally maps `xz_crc32()` to kernel `crc32_le()` when internal CRC isn’t used.
- Dependencies/config: kernel build behavior depends on `XZ_INTERNAL_CRC32`.
- Integration role: small ABI/spec header used by the stream decoder to interpret `.xz` framing.
- Risks: changing `vli_type` width changes decoder limits and some validation strength, as the comments note.
- Study notes: this is the concise spec-facing header; pair it with `dec_vli()` and stream-header/footer parsing in `xz_dec_stream.c`.
