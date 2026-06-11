# Research: sources/bpf-next/arch/arm/mach-s3c/irqs.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/irqs.h`
- Purpose: SoC-selector shim that currently just includes `irqs-s3c64xx.h`.
- Dependencies/integration: lets local code include a generic header while binding to S3C64XX-specific IRQ layout. Study note: this pattern repeats for several wrappers in this subtree.
