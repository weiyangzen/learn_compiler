# Research: sources/bpf-next/drivers/net/ethernet/3com/Makefile

Source group: `group-002378-1f63b9bfd4bc`
Grouped report: `Docs/researches/groups/group-002378-1f63b9bfd4bc_research.md`

## `sources/bpf-next/drivers/net/ethernet/3com/Makefile`
- Purpose: build wiring for 3Com Ethernet drivers.
- Important symbols: `obj-$(CONFIG_VORTEX) += 3c59x.o` and `obj-$(CONFIG_TYPHOON) += typhoon.o`.
- Integration role: directly maps Kconfig selections to compilation units in this directory.
- Risks/study notes: minimal file; any new driver source in this vendor directory must be added here to participate in the kernel build.
