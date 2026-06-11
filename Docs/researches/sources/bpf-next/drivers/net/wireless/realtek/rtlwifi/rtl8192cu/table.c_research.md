# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.c

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.c`
- Purpose: compiled-in register/value tables for CU MAC/BB/AGC/RF initialization and per-board power-group data.
- Important symbols: arrays such as `RTL8192CUPHY_REG_2TARRAY`, `RTL8192CUPHY_REG_1TARRAY`, `RTL8192CUPHY_REG_ARRAY_PG`, `RTL8192CURADIOA_2TARRAY`, `RTL8192CUMAC_2T_ARRAY`, AGC tables, and high-power (`*_HPARRAY`) variants.
- Dependencies: consumed by `hw.c` table selection and `phy.c`/`rf.c` loaders.
- Integration role: this is effectively firmware-like static configuration data shipped inside the module for multiple hardware cuts and board variants.
- Risks: opaque magic values dominate; correctness depends entirely on matching the right array to chip version/board type; there is no self-description beyond symbol names and array lengths.
- Study notes: treat this as hardware data, not logic; the interesting part is which loader uses which array and under what conditions.
