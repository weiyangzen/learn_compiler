# Research: sources/bpf-next/arch/arm/mach-s3c/pm-s3c64xx.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/pm-s3c64xx.c`
- Purpose: S3C64XX PM backend covering power domains, core save lists, wake-mask programming, suspend entry, and PM init hooks.
- Dependencies/integration: uses generic PM helpers, wake-mask sync, SYSCON/GPIO/MODEM register definitions, and generic PM domains (`pm_genpd_init`). Risks: power-domain on polling busy-loops with fixed retry count, wake IRQ table contains duplicated `MSM` disable entry, and only some domains expose status bits.
