# Research: sources/bpf-next/arch/sh/cchips/Kconfig

Source group: `group-000877-828b03d283a4`
Grouped report: `Docs/researches/groups/group-000877-828b03d283a4_research.md`

## `sources/bpf-next/arch/sh/cchips/Kconfig`
Purpose: Kconfig menu for SuperH companion-chip support, currently the HD64461 family. Key config: `HD6446X_SERIES`, choice `HD64461`, `HD64461_IRQ`, `HD64461_ENABLER`. Integration role: gates the companion-chip driver build and exposes the chained parent IRQ number as configuration. Study note: IRQ default `52` is treated as a platform contract elsewhere.
