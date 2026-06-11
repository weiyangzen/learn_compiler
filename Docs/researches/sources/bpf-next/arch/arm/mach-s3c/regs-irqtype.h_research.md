# Research: sources/bpf-next/arch/arm/mach-s3c/regs-irqtype.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/regs-irqtype.h`
- Purpose: common external-interrupt trigger encoding constants (`LOWLEV`, `HILEV`, `FALLEDGE`, `RISEEDGE`, `BOTHEDGE`).
- Dependencies/integration: `s3c64xx.c` translates Linux IRQ types into these encoded field values for EINT control registers. Risk: numeric encodings are hardware-specific and not Linux IRQ type values themselves.
