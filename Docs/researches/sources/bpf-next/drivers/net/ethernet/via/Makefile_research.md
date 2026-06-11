# Research: sources/bpf-next/drivers/net/ethernet/via/Makefile

Source group: `group-002672-f05646bebfab`
Grouped report: `Docs/researches/groups/group-002672-f05646bebfab_research.md`

## `sources/bpf-next/drivers/net/ethernet/via/Makefile`
- Purpose: build wiring for VIA drivers.
- Important symbols: `via-rhine.o` under `CONFIG_VIA_RHINE`, `via-velocity.o` under `CONFIG_VIA_VELOCITY`.
- Integration role: one object per driver; no shared VIA support library is used in this subset.
- Study notes: build structure mirrors the Kconfig split between Fast Ethernet Rhine and Gigabit Velocity.
