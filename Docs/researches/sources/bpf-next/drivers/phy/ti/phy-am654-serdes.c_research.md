# Research: sources/bpf-next/drivers/phy/ti/phy-am654-serdes.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-am654-serdes.c`
- Purpose: TI AM654x SERDES/PHY driver for PCIe and USB3, exposing one generic PHY plus three derived clock outputs; `serdes_am654_xlate()` also multiplexes lane function selection through a mux consumer and marks the block busy.
- Key symbols: `struct serdes_am654`, `serdes_am654_reg_fields[]`, `serdes_am654_pcie_init()`, `serdes_am654_usb3_init()`, PLL/TX/RX helpers, and custom clock mux logic via `serdes_am654_clk_mux_*()` backed by `serdes_am654_mux_table`.
- Dependencies/integration/risk: depends on regmap/regmap-field, syscon, mux, common PHY, DT clock provider, runtime PM; probe wires clocks from `clock-output-names` and `ti,serdes-clk`. Risks are heavy magic register programming for USB3, single-user `busy` policy, no rollback if `power_on()` enables PLL then TX/RX fails, and clock-parent search correctness depends entirely on `serdes_am654_mux_table` completeness.
