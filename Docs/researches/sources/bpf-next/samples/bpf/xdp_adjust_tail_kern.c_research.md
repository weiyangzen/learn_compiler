# Research: sources/bpf-next/samples/bpf/xdp_adjust_tail_kern.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_adjust_tail_kern.c`
- Purpose: XDP sample that turns oversized IPv4 packets into ICMP “fragmentation needed / packet too big” responses by shrinking tail/head space and synthesizing headers.
- Key pieces: mutable global `max_pcktsz` controls the threshold; `icmpcnt` array counts generated ICMP responses; `handle_ipv4()` trims excess payload with `bpf_xdp_adjust_tail()`, then `send_icmp4_too_big()` prepends new headers, swaps MACs, fills ICMP/IP fields, computes checksums, and returns `XDP_TX`.
- Integration/risk/study notes: driven by `xdp_adjust_tail_user.c`; only IPv4 is handled and the ICMP payload size is fixed; success depends on driver support for head/tail adjustment, and the program uses packet rewriting paths where verifier-sensitive bounds checks matter.
