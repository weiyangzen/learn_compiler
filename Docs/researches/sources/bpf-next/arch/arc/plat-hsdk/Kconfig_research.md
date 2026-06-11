# Research: sources/bpf-next/arch/arc/plat-hsdk/Kconfig

Source group: `group-000683-c8ad286fa701`
Grouped report: `Docs/researches/groups/group-000683-c8ad286fa701_research.md`

## `sources/bpf-next/arch/arc/plat-hsdk/Kconfig`
Purpose: platform Kconfig entry for Synopsys HSDK SoC. Important options are `ARC_SOC_HSDK` and selected capabilities like `ARC_HAS_ACCL_REGS`, `ARC_IRQ_NO_AUTOSAVE`, `ARC_FPU_SAVE_RESTORE`, `CLK_HSDK`, `RESET_HSDK`, and `HAVE_PCI`. Integration role: enables the HSDK-specific early platform code and related subsystems. Study note: unlike AXS10x, this is ARCv2-only and explicitly opts into several HS-class CPU features.
