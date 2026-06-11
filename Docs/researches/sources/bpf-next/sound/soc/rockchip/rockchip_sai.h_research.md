# Research: sources/bpf-next/sound/soc/rockchip/rockchip_sai.h

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_sai.h`
Purpose: register map and bitfield contract for the Rockchip SAI block. Key symbols: `SAI_XCR_*`, `SAI_FSCR_*`, `SAI_XFER_*`, `SAI_CKR_*`, `SAI_DMACR_*`, `SAI_INTCR/INTSR_*`, `SAI_STATUS_*`, version constants `SAI_VER_*`, and register offsets `SAI_*`. Dependencies/integration: consumed directly by `rockchip_sai.c` for all register programming and version gating. Risks/study notes: many macros encode “value minus one” semantics (`SBW`, `VDW`, `FW`, `FPW`, `MDIV`), so callers must pass logical widths/counts, not raw register values.
