# Research: sources/bpf-next/tools/testing/selftests/net/lib/xdp_metadata.bpf.c

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/xdp_metadata.bpf.c`
XDP BPF program that exercises `bpf_xdp_metadata_rx_hash()`: parses Ethernet/IPv4/IPv6 headers, optionally filters on configured L4 protocol/port from `map_xdp_setup`, fetches RSS hash/type, and stores results plus packet/error counters in `map_rss`. Dependencies are kfunc symbol `bpf_xdp_metadata_rx_hash`, array maps, safe packet-bound checks, and basic TCP/UDP parsing; integration is validation of XDP metadata exposure from drivers/kernel. Risks: only handles simple IPv4/IPv6 packets without extension-header traversal, and silently passes on unsupported formats. Study note: the local `enum xdp_rss_hash_type` mirrors a non-UAPI kernel enum, so keeping it synced matters.
