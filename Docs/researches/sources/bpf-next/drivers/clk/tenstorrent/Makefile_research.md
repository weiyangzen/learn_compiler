# Research: sources/bpf-next/drivers/clk/tenstorrent/Makefile

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/tenstorrent/Makefile`
- Single build rule: `obj-$(CONFIG_TENSTORRENT_ATLANTIS_PRCM) += atlantis-prcm.o`.
- This ties the Atlantis driver directly to the Kconfig symbol with no subcomponents or shared objects.
- Integration risk is low here; the file confirms the driver is currently monolithic rather than split by domain/reset/clock helpers.
