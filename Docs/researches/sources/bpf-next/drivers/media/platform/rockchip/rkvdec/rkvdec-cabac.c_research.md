# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.c

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.c`
- Purpose: defines static CABAC initialization data consumed by the Rockchip decoder backends for H.264 and HEVC.
- Important symbols: `CABAC_ENTRY()` expands one H.264 context row into four init sets; `rkvdec_h264_cabac_table[4][464][2]` stores `(m,n)` init pairs for the four H.264 CABAC init categories; `rkvdec_hevc_cabac_table[RKV_HEVC_CABAC_TABLE_SIZE]` is a flat byte table for HEVC.
- Dependencies: only includes [`rkvdec-cabac.h`] and relies on Linux integer types (`s8`, `u8`) from that header chain.
- Integration role: both H.264 and HEVC start paths copy these tables into coherent DMA “private tables” so hardware can read CABAC state seeds directly.
- Risks: this is effectively firmware-like data, so correctness is all-or-nothing; the undocumented H.264 ctxIdx 399..463 block and the opaque HEVC byte blob are hard to audit and easy to break if edited manually.
- Study notes: the H.264 comments map data back to H.264 spec section 9.3.1.1; most of the file is data, not logic, so the main thing to verify is consumers’ expected layout and size.
