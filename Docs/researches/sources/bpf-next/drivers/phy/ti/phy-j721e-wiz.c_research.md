# Research: sources/bpf-next/drivers/phy/ti/phy-j721e-wiz.c

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/phy/ti/phy-j721e-wiz.c`
- Purpose: wrapper/controller around Cadence/TI SERDES on J721E-family SoCs; it owns reset routing, lane mode setup, clock mux/divider export, optional Type-C lane swapping, and then instantiates the child `serdes` platform device.
- Key symbols: `struct wiz`, `wiz_regfield_init()`, `wiz_init()`, `wiz_mode_select()`, `wiz_clock_probe()/wiz_clock_register()`, reset-controller ops `wiz_phy_reset_assert/deassert()`, and SoC-specific `struct wiz_data` variants controlling register fields and clock topology.
- Dependencies/integration/risk: depends on regmap, syscon SCM, reset controller, clocks, GPIO `typec-dir`, DT child nodes, runtime PM, and OF clock providers. High-risk areas are dense SoC-specific register field selection, split clock-control paths between direct regmap and SCM override, lane-type inference from child `serdes` subnodes, and suspend/resume re-init that may disturb state if firmware/other drivers also touch WIZ settings.
