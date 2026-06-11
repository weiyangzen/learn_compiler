# Research: sources/bpf-next/drivers/net/mdio/mdio-mux-meson-g12a.c

Source group: `group-002688-bda4b4c2a947`
Grouped report: `Docs/researches/groups/group-002688-bda4b4c2a947_research.md`

## `sources/bpf-next/drivers/net/mdio/mdio-mux-meson-g12a.c`
Purpose: Amlogic G12A MDIO mux that can switch between external MDIO and an internal Ethernet PHY requiring an internal PLL/clock tree.

Important symbols/config: Internal PHY/PLL register blocks, custom CCF registration in `g12a_ephy_glue_clk_register()`, and switch handlers `g12a_enable_internal_mdio()` / `g12a_enable_external_mdio()`. Child IDs are fixed as external `0` and internal `1`.

Dependencies/integration: Uses generic `mdio_mux_init()`, MMIO register programming, and creates internal clocks (`mux`, `pll`) dynamically via clk framework.

Risks: Internal PHY enable sequence is long and timing-sensitive, including PLL lock polling and multiple hard-coded magic register values. This file is both a mux driver and a clock/PHY power-sequencing implementation, so integration surface is wider than other mux drivers.
