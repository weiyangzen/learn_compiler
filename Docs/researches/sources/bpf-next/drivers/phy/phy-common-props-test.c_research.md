# Research: sources/bpf-next/drivers/phy/phy-common-props-test.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-common-props-test.c`
- Purpose: KUnit coverage for the PHY common-property lookup API, specifically `rx-polarity` / `tx-polarity` parsing, name matching, default fallback, and unsupported-value rejection.
- Important symbols: each test builds a software `fwnode_handle` with `PROPERTY_ENTRY_*`; the main APIs under test are `phy_get_manual_rx_polarity()`, `phy_get_manual_tx_polarity()`, and one direct `phy_get_rx_polarity()` call to exercise `PHY_POL_AUTO`.
- Dependencies/integration: depends on KUnit, firmware node/property helpers, and `dt-bindings/phy/phy.h` enum values. It encodes the intended contract for the implementation in `phy-common-props.c`.
- Risks/study notes: coverage is focused on count mismatches, missing names, `"default"` fallback, and unsupported `AUTO`; it does not cover `NULL` lookup keys, `NULL` fwnodes, allocation/read failures, or TX generic API paths beyond the manual wrapper.
