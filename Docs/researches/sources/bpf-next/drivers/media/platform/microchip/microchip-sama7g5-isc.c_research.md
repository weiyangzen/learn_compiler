# Research: sources/bpf-next/drivers/media/platform/microchip/microchip-sama7g5-isc.c

Source group: `group-002191-cf99e61c89bf`
Grouped report: `Docs/researches/groups/group-002191-cf99e61c89bf_research.md`

## `sources/bpf-next/drivers/media/platform/microchip/microchip-sama7g5-isc.c`
SoC-specific glue for the SAMA7G5 XISC variant. Relative to SAMA5D2 it adds more controller output formats (`UYVY`, `VYUY`, `Y16`), MIPI-aware DT parsing via `microchip,mipi-mode`, different offsets, different DMA beat sizes, DPC/gamma configuration suited to the newer pipeline, and no required ISPCK (`ispck_required = false`). Integration role: same shared-core pattern as SAMA5D2, but tailored to the extended hardware layout and feature set. Risks/study notes: `gamma_max` is set to `0` while one gamma table is provided; that may be intentional for a single valid index or an off-by-one/default-control issue worth checking because the common core uses `V4L2_CID_GAMMA` range `0..gamma_max`. MIPI mode is only conveyed by setting `ISC_PFE_CFG0_MIPI` on parsed endpoints here; CSI transport details beyond that live outside this file.
