# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/fun_port.h

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/fun_port.h`
- Purpose: port-statistics enumeration header for Fungible Ethernet.
- Important symbols/config: `enum port_mac_rx_stats`, `enum port_mac_tx_stats`, and `enum port_mac_fec_stats` define numeric indices for DMA-populated port/MAC/FEC counters.
- Dependencies/integration: likely paired with the `stats` DMA area in `struct funeth_priv`; consumers must use these enums to decode device-provided counter arrays.
- Risks/study notes: pure ABI mapping; if firmware/stat layout changes, these enums become stale without compiler-visible failures.
