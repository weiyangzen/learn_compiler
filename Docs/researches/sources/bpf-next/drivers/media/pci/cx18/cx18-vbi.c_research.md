# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-vbi.c

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-vbi.c`
- Purpose: post-processes captured VBI data, either compressing raw VBI lines or decoding sliced VBI and optionally re-encoding it into MPEG private data.
- Important symbols: `copy_vbi_data()` builds an MPEG pack/private-stream payload with line masks and PTS; `compress_raw_buf()` strips SAV codes and padding; `compress_sliced_buf()` scans for EAV markers and asks the A/V subdevice to decode each VBI line; `_cx18_process_vbi_data()` swaps endianness, interprets the cx23418 VBI header, and rewrites buffer contents; `cx18_process_vbi_data()` applies this per-buffer across an MDL and adjusts `mdl->bytesused`.
- Dependencies: queue buffer swap helpers, V4L2 sliced VBI structs/subdev decode ops, and `cx->vbi` state maintained elsewhere.
- Integration role: sits after firmware DMA completion but before userspace consumption, normalizing firmware-specific raw payloads into Linux VBI representations and optional MPEG insertion data.
- Risks: `compress_raw_buf()` explicitly ignores the input `size`; comments note a “big assumption” that each buffer in the MDL holds one complete VBI frame ending at buffer end; magic header interpretation depends on swapped-endian semantics.
- Study notes: the code is half parser, half format translator. The internal buffer contents are rewritten in place, so studying `buf->bytesused` changes is key.
