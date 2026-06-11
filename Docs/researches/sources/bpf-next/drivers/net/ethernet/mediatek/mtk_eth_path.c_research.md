# Research: sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_path.c

Source group: `group-002546-9908dea6eba1`
Grouped report: `Docs/researches/groups/group-002546-9908dea6eba1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mediatek/mtk_eth_path.c`
Purpose: SoC-specific path fabric/mux configuration library for connecting a GMAC/GDM to the correct PHY or switch endpoint.

Important symbols/configuration: `struct mtk_eth_muxc` models one mux capability with a capability bit and `set_path` callback; `mtk_eth_path_name()` provides debug names for path IDs; per-mux setters update syscon/MMIO state for concrete routes such as `GMAC1/2 -> SGMII`, `GMAC2 -> GEPHY`, `GMAC2 -> 2.5G PHY`, `GDM1 -> ESW`. The dispatch table `mtk_eth_muxc[]` ties SoC capability bits like `MTK_ETH_MUX_GMAC12_TO_GEPHY_SGMII` to implementations.

Dependencies: depends on `mtk_eth_soc.h` for path IDs, capability bits, register constants, `mtk_is_netsys_v3_or_greater()`, `MTK_HAS_CAPS()`, and `mtk_m32()`. It also depends on regmap-backed syscon handles `eth->ethsys` and `eth->infra`.

Integration role: `mtk_eth_soc.c` calls `mtk_gmac_*_path_setup()` from phylink `.mac_config` before programming MAC mode. This file is therefore the bridge between abstract phylink interface mode changes and SoC routing hardware.

Risks: several setters always return `0` even when `updated` is false, so unsupported path/mux combinations can be silently ignored unless the top-level capability check catches them; `set_mux_gmac1_gmac2_to_sgmii_rgmii()` compares against `MTK_GMAC1_RGMII` / `MTK_GMAC2_RGMII` while the rest of the file uses `MTK_ETH_PATH_*` identifiers, which is a visible correctness risk if those names are not equivalent in the header; some setters use read-modify-write on shared syscon registers, so ordering with other path changes matters.

Study notes: the important abstraction is “path capability bit” vs “mux capability bit”. A path like `MTK_ETH_PATH_GMAC2_SGMII` is the requested end-to-end route; each SoC may need multiple mux callbacks to realize it.
