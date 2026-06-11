# Research: sources/bpf-next/arch/arm/mach-s3c/Makefile

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/Makefile`
Builds common init/CPU code always, ATAGS-only platform-device/UART setup conditionally, Samsung GPIO support, and PM/syscore helpers based on config. This makefile mirrors the legacy-vs-DT split in Kconfig.
