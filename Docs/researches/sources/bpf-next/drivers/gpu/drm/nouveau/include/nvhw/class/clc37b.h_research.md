# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37b.h

Source group: `group-001731-899e9ac36c0b`
Grouped report: `Docs/researches/groups/group-001731-899e9ac36c0b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc37b.h`
- Purpose: defines both DMA pushbuffer opcode layout and a small class with update and point-out programming.
- Important symbols: `NVC37B_DMA_*` encodes method, jump, non-incrementing method, and subdevice-mask instructions; `NVC37B_UPDATE` can optionally interlock with a window; `NVC37B_SET_POINT_OUT(b)` writes an output X/Y point.
- Dependencies/configuration: method encoding macros depend on a caller-side pushbuffer builder; `SET_POINT_OUT` index handling is external.
- Integration role: combines command-stream formatting knowledge with a lightweight display-related object that updates a point or viewport-like output.
- Risks/study notes: the file-level `#define NVC37B_DMA` is odd and content-free, so only the following field macros matter. Be careful not to confuse DMA opcode layout here with the different encoding scheme in `cl906f`.
