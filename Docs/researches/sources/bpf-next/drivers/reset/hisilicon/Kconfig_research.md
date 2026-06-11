# Research: sources/bpf-next/drivers/reset/hisilicon/Kconfig

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/hisilicon/Kconfig`
Purpose: Kconfig entries for HiSilicon reset drivers.

Important symbols/configuration: `COMMON_RESET_HI3660` and `COMMON_RESET_HI6220` are independent tristates, both defaulting on `ARCH_HISI`.

Dependencies/integration: Maps directly to the two source files in `hisilicon/Makefile`.

Risks/study notes: Naming uses `COMMON_RESET_*` rather than `RESET_*`, so searches for `CONFIG_RESET_` alone will miss them.
