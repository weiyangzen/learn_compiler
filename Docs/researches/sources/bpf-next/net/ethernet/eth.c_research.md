# Research: sources/bpf-next/net/ethernet/eth.c

Source group: `group-004058-c9317713ae99`
Grouped report: `Docs/researches/groups/group-004058-c9317713ae99_research.md`

## `sources/bpf-next/net/ethernet/eth.c`
Purpose: core Ethernet L2 helpers for `net_device` implementations: header creation/parsing, protocol classification, default device setup, GRO offload hooks, and MAC-address sourcing from firmware/platform/NVMEM. Important symbols: `eth_header()`, `eth_type_trans()`, `ether_setup()`, `alloc_etherdev_mqs()`, `eth_gro_receive()/eth_gro_complete()`, and the exported MAC helpers `eth_platform_get_mac_address()`, `fwnode_get_mac_address()`, `device_get_ethdev_address()`. Dependencies/integration: used by generic netdev drivers via `header_ops`, `alloc_netdev_mqs()`, GRO packet offload registration (`fs_initcall`), DSA receive paths, OF/fwnode/NVMEM infrastructure, and ARP/neighbour cache code. Risks/study notes: `eth_header()` returns `-ETH_HLEN` when destination resolution is deferred; `eth_type_trans()` contains legacy 802.3/IPX heuristics and a DSA fast-path; MAC lookup order prefers firmware-node properties over NVMEM and rejects all-zero addresses.
