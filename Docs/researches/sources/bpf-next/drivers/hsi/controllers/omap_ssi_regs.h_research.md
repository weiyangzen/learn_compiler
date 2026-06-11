# Research: sources/bpf-next/drivers/hsi/controllers/omap_ssi_regs.h

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hsi/controllers/omap_ssi_regs.h`
- Purpose: hardware register map and bit definitions for OMAP SSI SYS, SST, SSR, and GDD blocks.
- Important symbols: register offsets such as `SSI_MPU_STATUS_REG`, `SSI_WAKE_REG`, `SSI_SST_*`, `SSI_SSR_*`, `SSI_GDD_*`; protocol-critical flags include `SSI_DATAACCEPT`, `SSI_DATAAVAILABLE`, `SSI_BREAKDETECTED`, `SSI_ERROROCCURED`, DMA `SSI_CCR_ENABLE`, and clock gating `SSI_CLK_AUTOGATING_ON`.
- Integration role: this is the MMIO contract used by both controller and port drivers; it is the hardware-facing ABI in this subset.
- Risks/study notes: many macros encode packed address arithmetic (`port`, `irq`, `channel`), so misuse silently targets wrong registers. The divisor, frame size, and mode constants are central to understanding suspend/resume restore and transfer start logic.
