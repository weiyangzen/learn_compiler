# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.c

Source group: `group-002865-23b64b7100a4`
Grouped report: `Docs/researches/groups/group-002865-23b64b7100a4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/table.c`
- Purpose: compiled-in initialization data tables for MAC, BB, AGC, RF, and power-group configuration.
- Important symbols/configuration: `RTL8192CEPHY_REG_{1T,2T}ARRAY`, `RTL8192CEPHY_REG_ARRAY_PG`, `RTL8192CE_RADIO{A,B}_{1T,2T}ARRAY`, `RTL8192CEMAC_2T_ARRAY`, `RTL8192CEAGCTAB_{1T,2T}ARRAY`; arrays are consumed sequentially as `(addr, value)` or `(addr, mask, value)` tuples.
- Dependencies: consumed by `phy.c` table-loader functions; register meanings come from `reg.h`.
- Integration role: declarative hardware bring-up content embedded into the module binary, replacing external firmware/header scripts for MAC/BB/RF setup.
- Risks: opaque magic data, difficult to review semantically; array ordering is part of the hardware contract; 1T/2T and A/B path variants must stay aligned with chip-version/RF-type detection.
- Study notes: for reverse engineering, group arrays by consumer: MAC table -> `_rtl92c_phy_config_mac_with_headerfile()`, PHY/AGC/PG tables -> BB config, radio tables -> RF config.
