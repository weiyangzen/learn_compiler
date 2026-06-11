# Research: sources/bpf-next/drivers/net/ethernet/mediatek/Kconfig

Source group: `group-002546-9908dea6eba1`
Grouped report: `Docs/researches/groups/group-002546-9908dea6eba1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/Kconfig`
Purpose: Kconfig entry point for MediaTek Ethernet drivers in this subtree.

Important symbols/configuration: `NET_VENDOR_MEDIATEK` gates the submenu; `NET_MEDIATEK_SOC_WED` auto-enables WED support when the SoC driver is enabled on supported arches; `NET_MEDIATEK_SOC` builds the main SoC Gigabit Ethernet driver; `NET_MEDIATEK_STAR_EMAC` builds the separate STAR MAC driver. `NET_MEDIATEK_SOC` selects infrastructure the driver code clearly relies on: `PHYLINK`, `DIMLIB`, `PAGE_POOL`, `PCS_MTK_LYNXI`, `REGMAP_MMIO`, `GENERIC_ALLOCATOR`, etc.

Dependencies: architecture gating is explicit (`ARCH_MEDIATEK`, `ARCH_AIROHA`, `SOC_MT7621`, `SOC_MT7620`, `COMPILE_TEST`). The main driver has `depends on NET_DSA || !NET_DSA`, which is tautological in isolation and therefore does not actually constrain build visibility.

Integration role: this file determines whether the objects in the Makefile are built and ensures required subsystems are selected before `mtk_eth_soc.c` and friends compile.

Risks: the tautological `NET_DSA || !NET_DSA` line is easy to misread as a real dependency; `NET_MEDIATEK_SOC_WED` is `def_bool NET_MEDIATEK_SOC != n`, so WED support follows the main driver automatically rather than being an independently prompted option.

Study notes: the `select`s map closely to visible code paths: phylink integration, page-pool/XDP RX handling, regmap-based syscon access, Lynxi PCS handling, and SRAM allocation via generic allocator.
