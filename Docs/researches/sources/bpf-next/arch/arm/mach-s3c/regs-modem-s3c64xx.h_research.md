# Research: sources/bpf-next/arch/arm/mach-s3c/regs-modem-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/regs-modem-s3c64xx.h`
- Purpose: defines modem-block register addresses and a couple of control bits like `MIFPCON_INT2M_LEVEL` and `MIFPCON_LCD_BYPASS`.
- Dependencies/integration: PM save lists preserve `S3C64XX_MODEM_MIFPCON`; generic IO mapping also reserves `S3C64XX_VA_MODEM`. Study note: only a small subset is used in visible code.
