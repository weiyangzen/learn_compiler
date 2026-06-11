# Research: sources/bpf-next/drivers/soc/rockchip/Makefile

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/rockchip/Makefile`
Purpose: Build mapping for Rockchip SoC support objects.

Important symbols/configuration: `grf.o`, `io-domain.o`, and `dtpm.o` are compiled under `CONFIG_ROCKCHIP_GRF`, `CONFIG_ROCKCHIP_IODOMAIN`, and `CONFIG_ROCKCHIP_DTPM` respectively.

Dependencies/integration: Direct reflection of Kconfig.

Risks/study notes: None beyond the Kconfig/module constraints.
