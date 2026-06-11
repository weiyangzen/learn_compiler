# Research: sources/bpf-next/drivers/media/cec/Makefile

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/Makefile`
- Purpose: top-level build aggregator for CEC subsystem.
- Important symbols/config: always descends into `core/`, `i2c/`, `platform/`, `usb/` via `obj-y`.
- Dependencies/integration: actual object generation inside subdirs remains controlled by their local `obj-$(CONFIG_...)` logic and top-level `CONFIG_CEC_CORE` inclusion from `drivers/media/Makefile`.
- Risks/study notes: unconditional subtree descent means “empty” directories are expected to self-filter via their own Makefiles/Kconfig.
