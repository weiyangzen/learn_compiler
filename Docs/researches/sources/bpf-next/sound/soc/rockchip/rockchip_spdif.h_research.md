# Research: sources/bpf-next/sound/soc/rockchip/rockchip_spdif.h

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_spdif.h`
Purpose: bitfields and register offsets for Rockchip SPDIF. Key symbols: `SPDIF_CFGR_*`, `SPDIF_DMACR_*`, `SPDIF_XFER_*`, `SPDIF_CHNSRn()`, and core offsets like `SPDIF_CFGR`, `SPDIF_SMPDR`, `SPDIF_VERSION`. Dependencies/integration: used exclusively by `rockchip_spdif.c` for divider/format/DMA control. Risks/study notes: naming typo `SDPIF_CFGR_VDW_MASK` is intentional in this header and matched by users; `FIELD_PREP()`-based macros expect logical values, not pre-shifted ones.
