# Research: sources/bpf-next/include/linux/platform_data/mdio-bcm-unimac.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mdio-bcm-unimac.h`
Purpose: Broadcom UniMAC MDIO bus platform data. Key symbols: `struct unimac_mdio_pdata { phy_mask, wait_func, wait_func_data, bus_name, clk }` and driver name macro. Integration role is supplying PHY scan mask, custom wait primitive, naming, and clock handle. Risks/study: `wait_func` is opaque and timing-sensitive; `phy_mask` directly affects bus enumeration.
