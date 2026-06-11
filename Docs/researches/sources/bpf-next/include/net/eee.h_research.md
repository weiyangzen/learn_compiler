# Research: sources/bpf-next/include/net/eee.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/eee.h`
Purpose: compact internal representation of Energy Efficient Ethernet configuration. Important symbols: `struct eee_config`, `eeecfg_mac_can_tx_lpi()`, and conversion helpers to/from `struct ethtool_keee`. Dependencies/integration: used by MAC drivers and ethtool-facing code to store a simplified EEE state. Risks/study notes: helpers only copy booleans/timer; there is no validation or negotiation logic here.
