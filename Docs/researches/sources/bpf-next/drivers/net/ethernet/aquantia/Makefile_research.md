# Research: sources/bpf-next/drivers/net/ethernet/aquantia/Makefile

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/Makefile`
- Purpose: wires the Aquantia vendor directory into Kbuild.
- Important symbols: `obj-$(CONFIG_AQTION) += atlantic/`.
- Integration role: when `CONFIG_AQTION=y/m`, the `atlantic` subdirectory is entered and built.
- Study notes: all functional composition is deferred to `atlantic/Makefile`.
