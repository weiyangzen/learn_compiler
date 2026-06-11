# Research: sources/bpf-next/arch/arm/mach-s3c/regs-gpio-s3c64xx.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/regs-gpio-s3c64xx.h`
- Purpose: full S3C64XX GPIO/SPCON/external-interrupt/sleep register map and bitfields, including bank base addresses, EINT control/pending/mask registers, and sleep-mode controls like `S3C64XX_SLPEN`.
- Dependencies/integration: used across GPIO config, IRQ demux/type programming, PM, keypad/MMC/LCD setup, and sleep assembly. Risks: direct register programming is pervasive, so misusing a bank offset or sleep bit can break muxing or wake behavior globally.
