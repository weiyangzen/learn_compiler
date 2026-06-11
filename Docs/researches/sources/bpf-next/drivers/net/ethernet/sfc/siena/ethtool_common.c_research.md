# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool_common.c

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/ethtool_common.c`
- Purpose: shared Siena ethtool implementation for stats, self-test strings/data, pause settings, flow steering rules, RSS config, module EEPROM/info, reset, and link settings.
- Important symbols: `struct efx_sw_stat_desc`, `efx_siena_ethtool_self_test()`, `efx_ethtool_fill_self_tests()`, `efx_siena_ethtool_get_stats()`, `efx_ethtool_set_class_rule()`, RSS helpers `get/set_rxfh*()`.
- Dependencies: consumes `selftest.h`, filter APIs from `efx.h`, MCDI PHY/module helpers, per-channel/per-queue stats, and loopback/reset enums.
- Integration role: converts driver-internal structures into ethtool-visible names, counters, and RX classification rules; it is effectively the ethtool ABI formatter for Siena.
- Risks: filter rule translation is strict and rejects partial masks for many fields; self-test string ordering must stay identical between count, string fill, and data fill; stats collection mixes locked NIC stats with unlocked per-queue packet counts.
- Study notes: the self-test and RXNFC code are the densest parts. For RX flow steering, follow the reversible mapping between `struct efx_filter_spec` and `struct ethtool_rx_flow_spec`.
