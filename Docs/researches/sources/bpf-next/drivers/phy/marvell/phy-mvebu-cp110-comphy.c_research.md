# Research: sources/bpf-next/drivers/phy/marvell/phy-mvebu-cp110-comphy.c

Source group: `group-002977-01ca585269d8`
Grouped report: `Docs/researches/groups/group-002977-01ca585269d8_research.md`

## `sources/bpf-next/drivers/phy/marvell/phy-mvebu-cp110-comphy.c`
- Purpose: CP110 COMPHY driver that prefers firmware-assisted configuration through ARM SMC and falls back to an in-kernel “legacy” path for some Ethernet modes.
- Important symbols: `mvebu_comphy_cp110_modes[]` maps lane/port/mode/submode to both firmware mode IDs and legacy mux values; `COMPHY_FW_PARAM_*` macros encode the SMC ABI; `mvebu_comphy_smc()` issues `COMPHY_SIP_POWER_ON/OFF`; legacy helpers implement SGMII/RXAUI/10GBASE-R programming.
- Dependencies/integration: generic PHY `.set_mode/.power_on/.power_off`, system-controller regmap, several clocks (`mg_clk`, `mg_core_clk`, `axi_clk`), firmware that understands the COMPHY SMC IDs, DT child lanes plus phandle arg 0 as port.
- Risks: firmware fallback is incomplete: `mvebu_comphy_power_on_legacy()` only supports Ethernet submodes, so SATA/USB3/PCIe still fail if SMC is unsupported; probe intentionally does not power anything off for compatibility, leaving initial state firmware-dependent.
- Study notes: `PHY_INTERFACE_MODE_1000BASEX` is normalized to `SGMII`; PCIe submode is repurposed as lane width.
