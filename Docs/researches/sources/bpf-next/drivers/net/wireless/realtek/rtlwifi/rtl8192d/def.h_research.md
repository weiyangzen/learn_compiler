# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/def.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/def.h`
- Purpose: 8192D-specific hardware definitions: version encoding, RF/path constants, queue selectors, channel plans, and a few shared helper structs.
- Important symbols: `enum version_8192d`, IC/RF/cut masks and predicates (`IS_92D_*`, `IS_1T1R`, etc.), `enum rf_optype`, `enum rtl_desc_qsel`, `enum channel_plan`, `struct phy_sts_cck_8192d`, `struct h2c_cmd_8192c`, and `struct txpower_info`.
- Dependencies: this file is self-contained within the visible subset and defines many macros other variants inherit conceptually.
- Integration role: version/board decoding foundation for 8192D-common code and a source of shared enums like descriptor queue selectors.
- Risks: heavy macro encoding of chip identity is hard to audit; several names still reference 8192C (`h2c_cmd_8192c`) inside 8192D definitions, reflecting cross-generation reuse.
- Study notes: even when researching CU/CE code, this file clarifies common queue selector meanings (`QSLT_*`) and the style of Realtek version-bit encoding.
