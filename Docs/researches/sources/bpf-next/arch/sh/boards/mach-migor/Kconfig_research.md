# Research: sources/bpf-next/arch/sh/boards/mach-migor/Kconfig

Source group: `group-000876-e515f0317eaa`
Grouped report: `Docs/researches/groups/group-000876-e515f0317eaa_research.md`

## `sources/bpf-next/arch/sh/boards/mach-migor/Kconfig`
Purpose: Kconfig choice for Migo-R LCD panel type. Important configuration: mutually exclusive `SH_MIGOR_QVGA` and `SH_MIGOR_RTA_WVGA`, defaulting to QVGA. Integration role: controls which LCDC interface mode and optional panel helper object are compiled. Risks/study: `setup.c` has large `#if` blocks tied directly to this choice.
