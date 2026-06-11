# Research: sources/bcc/examples/networking/xdp/xdp_drop_count.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/xdp/xdp_drop_count.py`
- Purpose: XDP/tc example dropping packets and counting them by L3 protocol.
- Key symbols/config: CLI chooses skb/driver/hardware mode; embedded C uses configurable `MAPTYPE`, `CTXTYPE`, and `RETURNCODE`; parser handles up to two VLAN headers and counts IPv4/IPv6 next-protocol IDs in `dropcnt`.
- Integration/risk/study notes: demonstrates compile-time specialization and XDP attach modes; hardware-offload mode switches to a non-percpu array and requires passing `device` into `BPF(...)`.
