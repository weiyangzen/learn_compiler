# Research: sources/bpf-next/drivers/net/ieee802154/Makefile

Source group: `group-002682-d96e57826743`
Grouped report: `Docs/researches/groups/group-002682-d96e57826743_research.md`

## `sources/bpf-next/drivers/net/ieee802154/Makefile`
- Purpose: maps Kconfig symbols to object files for IEEE 802.15.4 drivers.
- Important symbols/config: `obj-$(CONFIG_...) += ...` lines for each driver module/object.
- Dependencies/integration: directly paired with the Kconfig entries; kernel build system includes only selected drivers.
- Risks: minimal; any mismatch between Kconfig symbol names and object lines would break builds or hide drivers.
- Study notes: good quick inventory of build targets in this subdirectory.
