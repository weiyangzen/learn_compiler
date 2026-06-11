# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-dec23.h

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-dec23.h`
- Purpose: state definition and API for codec2/3 decompression.
- Important symbols: `struct pwc_dec23_private` contains mutex, cached mode byte, bit reservoir state, temporary 4x4 block storage, decode tables, and precomputed color/subblock tables; exported `pwc_dec23_init()` and `pwc_dec23_decompress()`.
- Integration role: provides the persistent per-device workspace needed by `pwc-dec23.c`.
- Risks/study notes: state object is large; repeated per-device allocation inside `struct pwc_device` matters for memory footprint.
