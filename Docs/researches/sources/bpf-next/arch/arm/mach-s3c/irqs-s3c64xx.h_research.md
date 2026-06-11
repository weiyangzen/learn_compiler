# Research: sources/bpf-next/arch/arm/mach-s3c/irqs-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/irqs-s3c64xx.h`
- Purpose: static IRQ namespace for S3C64XX; defines VIC offsets, `IRQ_VIC0_BASE`/`IRQ_VIC1_BASE`, per-source IRQ macros, linear external IRQs via `S3C_EINT(x)`, grouped GPIO IRQ ranges, and terminal counts like `IRQ_BOARD_START`/`S3C64XX_NR_IRQS`.
- Dependencies/integration: used by board files, DMA, PM, and IRQ init to bind hardware lines to Linux IRQ numbers. Risks: several aliases share lines (`IRQ_S3C6410_IIC1` vs `IRQ_CAMIF_MC`, `IRQ_HSMMC2`=`IRQ_SPI1`, `IRQ_TC`=`IRQ_PENDN`), so callers must not assume uniqueness; group-base arithmetic is fragile if counts change.
