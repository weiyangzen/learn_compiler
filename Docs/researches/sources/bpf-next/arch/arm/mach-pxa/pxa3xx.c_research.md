# Research: sources/bpf-next/arch/arm/mach-pxa/pxa3xx.c

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa3xx.c`
Purpose: main PXA3xx SoC support for PM, external wakeup IRQs, map-io, NAND arbitration fixup, and base init. Key symbols/config: `wakeup_src`, standby/suspend helpers using SRAM and `cpu_suspend()`, `pxa3xx_set_wake()`, external wake IRQ chip `pxa_ext_wakeup_chip`, `pxa3xx_io_desc`, and `pxa3xx_init()` disabling `NDCR_ND_ARB_EN`. Dependencies/integration: relies on `pm_enter_standby_*` assembly blobs, MFP syscore, `irq.c` DT init, wakeup registers in `pxa3xx-regs.h`, and common restart/watchdog infrastructure. Risks/study notes: suspend refuses to proceed with no configured wake sources; resume flow assumes boot ROM/OBM semantics and writes a resume address into SDRAM at `0xc0000000`; external wake IRQs are layered on top of the core PXA IRQ controller.
