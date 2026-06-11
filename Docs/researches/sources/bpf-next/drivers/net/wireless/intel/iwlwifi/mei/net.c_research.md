# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/net.c

Source group: `group-002810-c4d2d501f377`
Grouped report: `Docs/researches/groups/group-002810-c4d2d501f377_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mei/net.c`
Provides SAP RX/TX packet filtering and copying logic for frames shared with CSME, centered on `iwl_mei_rx_filter()` for inbound traffic and `iwl_mei_tx_copy_to_csme()` for DHCP egress mirroring. It parses Ethernet, ARP, IPv4, TCP/UDP, ICMP, and partial ICMPv6 metadata using `struct iwl_sap_oob_filters` from `sap.h`, skb header helpers, and `iwl_mei_add_data_to_ring()` from `main.c`.

Its integration role is policy enforcement for “which packets should also reach CSME”, with host-pass vs consume decisions mapped to Linux `rx_handler_result_t`. Risks/study notes: IPv6 filtering is effectively unimplemented (`TODO` stub), malformed/truncated packets usually fall back to host handling, and DHCP copying rebuilds an Ethernet header from 802.11 metadata, so header assumptions and headroom correctness matter.
