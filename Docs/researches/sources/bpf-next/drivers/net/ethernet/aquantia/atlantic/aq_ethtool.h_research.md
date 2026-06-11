# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.h

Source group: `group-002391-d1e1b7b8a7c6`
Grouped report: `Docs/researches/groups/group-002391-d1e1b7b8a7c6_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ethtool.h`
- Purpose: ethtool-facing declarations and module EEPROM constants.
- Important symbols: `extern const struct ethtool_ops aq_ethtool_ops;`, `AQ_PRIV_FLAGS_MASK`, SFF-8472 I2C addresses and offsets.
- Dependencies/integration: consumed by `aq_main.c` and `aq_ethtool.c`; the SFF constants are used by the module-info and EEPROM-read helpers.
- Study notes: private flags are constrained to loopback bits only via `AQ_PRIV_FLAGS_MASK`.
