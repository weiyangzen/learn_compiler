# Research: sources/bpf-next/drivers/media/pci/Makefile

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/pci/Makefile`
Directory-level build map for PCI media drivers, mixing always-visited subdirs and config-gated ones. Important role is keeping alphabetical object inclusion and mapping `CONFIG_VIDEO_*` / `CONFIG_DVB_*` options to subdirectories; risk is maintenance drift between Kconfig and Makefile. Study note: compare with `pci/Kconfig` when auditing enabled driver coverage.
