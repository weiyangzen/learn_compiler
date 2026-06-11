# Research: sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.h

Source group: `group-002208-b22c646bab5d`
Grouped report: `Docs/researches/groups/group-002208-b22c646bab5d_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkvdec/rkvdec-cabac.h`
- Purpose: exports CABAC table declarations and the HEVC table size constant.
- Important symbols: `RKV_HEVC_CABAC_TABLE_SIZE` is `27456`; externs expose `rkvdec_h264_cabac_table` and `rkvdec_hevc_cabac_table`.
- Dependencies: includes `<linux/types.h>` for fixed-width integer types.
- Integration role: shared contract between the table-definition TU and codec backends that DMA-copy the tables into hardware-visible memory.
- Risks: the HEVC size macro is ABI-relevant for buffer layout; changing it without changing all consumers would corrupt later fields in private tables.
- Study notes: this header is intentionally minimal; it defines the memory contract, not the decode algorithm.
