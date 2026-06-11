# Research: sources/bpf-next/arch/arm/mach-s3c/map-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/map-s3c64xx.h`
- Purpose: physical address catalog for S3C64XX peripherals and external chip-select regions, plus compatibility aliases (`S3C_PA_*`, `SAMSUNG_PA_*`) and UART VA derivation macros.
- Dependencies/integration: foundational for board resources, low-level IO tables, DMA, MMC, USB PHY, framebuffer, and IRQ setup. Risks: mixed legacy aliases can obscure which block is really referenced, and comments note shared register regions (`ONENAND1` vs NAND) depending on POP version.
