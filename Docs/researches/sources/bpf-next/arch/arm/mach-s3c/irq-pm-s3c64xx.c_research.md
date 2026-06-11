# Research: sources/bpf-next/arch/arm/mach-s3c/irq-pm-s3c64xx.c

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/irq-pm-s3c64xx.c`
Registers syscore suspend/resume save/restore of S3C64xx IRQ controller, external interrupt filter/config, and UART interrupt masks for non-DT boots. Dependencies are PM save helpers, UART register layouts, and S3C64xx GPIO interrupt registers; study note: this file is explicitly bypassed for DT because pinctrl/UART drivers are expected to own state restore there.
