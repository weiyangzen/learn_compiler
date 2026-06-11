# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-hdr.c

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-hdr.c`
- Purpose: local MJPEG header scanner/parser for SOI/SOF-based stream introspection.
- Important symbols: `delta_mjpeg_read_header()`, helper `delta_mjpeg_read_sof()`, marker constants `MJPEG_SOI`, `MJPEG_SOF_0`, `MJPEG_SOF_1`.
- Dependencies: DELTA core for logging/context and `delta-mjpeg.h` for header structs.
- Integration role: provides the early stream probe used before firmware decode startup, allowing V4L2 stream/frame info negotiation.
- Risks: parser is intentionally shallow; it only extracts SOF dimensions/component count and does not validate the full JPEG syntax; raw pointer casts to `__be16 *` assume unaligned access is acceptable on target architectures.
- Study notes: `data_offset` records the SOI position so firmware decode can skip leading junk/prefix bytes in the AU.
