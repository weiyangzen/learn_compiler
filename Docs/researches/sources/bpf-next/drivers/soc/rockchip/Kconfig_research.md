# Research: sources/bpf-next/drivers/soc/rockchip/Kconfig

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/rockchip/Kconfig`
Purpose: Kconfig menu for Rockchip SoC helper drivers.

Important symbols/configuration: `ROCKCHIP_GRF` is bool and defaults on for `ARCH_ROCKCHIP`; `ROCKCHIP_IODOMAIN` is tristate and depends on OF; `ROCKCHIP_DTPM` is tristate, depends on `DTPM && m`, and describes the platform DTPM hierarchy.

Dependencies/integration: Gates the three sources in the Rockchip `Makefile`.

Risks/study notes: `ROCKCHIP_DTPM` being module-only (`&& m`) means it cannot be built-in alongside built-in DTPM consumers.
