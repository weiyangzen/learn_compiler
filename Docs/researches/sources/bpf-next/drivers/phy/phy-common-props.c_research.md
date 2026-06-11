# Research: sources/bpf-next/drivers/phy/phy-common-props.c

Source group: `group-002980-abc36c0b1d9e`
Grouped report: `Docs/researches/groups/group-002980-abc36c0b1d9e_research.md`

## `sources/bpf-next/drivers/phy/phy-common-props.c`
- Purpose: shared helpers to read per-mode PHY polarity properties from firmware nodes, with wrappers for RX/TX and “manual only” variants.
- Important symbols: `fwnode_get_u32_prop_for_name()` is the core lookup routine; `phy_get_polarity_for_mode()` adds supported-value filtering; exported ABI is `phy_get_rx_polarity()`, `phy_get_tx_polarity()`, `phy_get_manual_rx_polarity()`, and `phy_get_manual_tx_polarity()`.
- Dependencies/integration: uses generic fwnode/property APIs, dynamic allocation for array reads, kernel logging, and exports GPL symbols for other PHY drivers.
- Risks/study notes: `n_props <= 0` is treated as “missing property” and silently falls back to the default, so negative count errors are not distinguished from absence. The helper also treats the single-value case specially, effectively ignoring `names_title` lookup if only one numeric entry exists.
