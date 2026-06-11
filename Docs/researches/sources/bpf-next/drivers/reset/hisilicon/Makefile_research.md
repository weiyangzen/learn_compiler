# Research: sources/bpf-next/drivers/reset/hisilicon/Makefile

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/hisilicon/Makefile`
Purpose: Build manifest for HiSilicon reset controllers.

Important symbols/configuration: `CONFIG_COMMON_RESET_HI6220 -> hi6220_reset.o`, `CONFIG_COMMON_RESET_HI3660 -> reset-hi3660.o`.

Dependencies/integration: Simple one-to-one mapping with the local Kconfig symbols.

Risks/study notes: No shared helper object; each driver is self-contained.
