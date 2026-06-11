# Research: sources/bcc/examples/networking/xdp/xdp_redirect_map.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/xdp/xdp_redirect_map.py`
- Purpose: redirects packets from one interface to another using `BPF_DEVMAP`.
- Key symbols/config: `tx_port` devmap with slot 0 set to output ifindex, `rxcnt` counter, and `swap_src_dst_mac()` before `redirect_map(0, 0)`.
- Integration/risk/study notes: attaches a dummy XDP program to the egress interface too; like the MAC-swap example, only L2 is rewritten.
