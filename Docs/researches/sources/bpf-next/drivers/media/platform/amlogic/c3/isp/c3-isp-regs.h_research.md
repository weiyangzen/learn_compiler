# Research: sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-regs.h

Source group: `group-002179-dc943e173624`
Grouped report: `Docs/researches/groups/group-002179-dc943e173624_research.md`

## `sources/bpf-next/drivers/media/platform/amlogic/c3/isp/c3-isp-regs.h`
- Purpose: Central register/bitfield map for the C3 ISP core, resizer/scaler, 3A statistics, writeback, color-matrix, and related display-path blocks.
- Important symbols/config: Defines top-level path/IRQ control (`ISP_TOP_*`), image-processing enables (`ISP_TOP_FEO/FED/BEO/BED_*`), 3A control/geometry (`ISP_AF_*`, `ISP_AE_*`, `ISP_AWB_*`), LUT/matrix programming (`ISP_PST_GAMMA_*`, `ISP_CCM_*`, `ISP_CM0_*`), resizer/display path registers (`DISP0_*`, `ISP_SCALE0_*`), and stats DMA write registers (`VIU_DMAWR_*`).
- Dependencies/integration: Consumed throughout the C3 ISP driver family. Macros encode ABI-like hardware contracts, especially field widths, base-address shifts, and “size minus one” end-coordinate conventions.
- Risks/study notes: Many macros assume callers pass already-ranged values; there is no automatic masking before shifting. Several address macros encode hardware alignment, e.g. DMA base address fields shift by 4, writeback base by 4, some end coordinates store `x - 1`. Any bug here propagates silently across multiple driver units.
