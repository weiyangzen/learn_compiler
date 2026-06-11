# Research: sources/bpf-next/arch/arm/mach-s3c/pm.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/pm.c`
- Purpose: common Samsung suspend-to-RAM flow for legacy S3C machines; owns wake-mask globals, external-EINT wake toggling, `platform_suspend_ops`, and the high-level enter/restore sequence.
- Dependencies/integration: delegates to SoC hooks from `pm-core.h`, UART save/restore from external PM support, GPIO save/restore, and `cpu_suspend()`. Risks: non-DT mode refuses suspend if no wake sources are enabled, but DT mode skips that guard and GPIO save/restore path entirely.
