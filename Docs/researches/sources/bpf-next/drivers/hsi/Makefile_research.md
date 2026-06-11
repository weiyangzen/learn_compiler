# Research: sources/bpf-next/drivers/hsi/Makefile

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hsi/Makefile`
Purpose: build wiring for the HSI subsystem.

Important symbols/configuration: `obj-$(CONFIG_HSI) += hsi.o`; `hsi-objs := hsi_core.o`; `hsi-$(CONFIG_HSI_BOARDINFO) += hsi_boardinfo.o`; `obj-y += controllers/` and `obj-y += clients/` always descend into subdirs, with their contents still gated by their own configs.

Dependencies: `CONFIG_HSI` and `CONFIG_HSI_BOARDINFO` from Kconfig.

Integration role: defines the core composite object and ensures controller/client subdirectories are included in the build tree.

Risks: the unconditional `obj-y` subdir inclusion means per-file config guards in child Makefiles must be correct; otherwise dead or unwanted objects could creep in.

Study notes: short but important for understanding how `hsi_core.o` and optional `hsi_boardinfo.o` become `hsi.o`.
