# Research: sources/bcc/examples/networking/xdp/xdp_macswap_count.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/xdp/xdp_macswap_count.py`
- Purpose: XDP example that counts packets by L3 protocol and reflects UDP traffic back out by swapping MAC addresses and returning `XDP_TX`.
- Key symbols/config: `swap_src_dst_mac()`, `BPF_PERCPU_ARRAY(dropcnt, long, 256)`, one- or two-VLAN parser, protocol-specific branch for `IPPROTO_UDP`.
- Integration/risk/study notes: demonstrates in-place frame mutation; only L2 headers are rewritten, so practical use is limited to controlled networks.
