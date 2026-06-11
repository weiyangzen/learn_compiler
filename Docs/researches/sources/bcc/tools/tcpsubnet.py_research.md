# Research: sources/bcc/tools/tcpsubnet.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpsubnet.py`
- Purpose: aggregates bytes sent by TCP destination subnet, with user-provided or default subnet buckets.
- Important symbols: generated BPF branches from `generate_bpf_subnets()` compare `dst & mask`; `ipv4_send_bytes` is keyed by subnet index; Python `parse_subnets()` validates CIDR strings and `formatFn` rescales units.
- Dependencies/config: kprobe on `tcp_sendmsg`, JSON or plain output, interval loop, IPv4-only subnet parsing.
- Integration role: a specialized summary view built on top of TCP send events rather than full flow tracking.
- Risks/study notes: classification is first-match only because of `categorized`, so subnet ordering matters; only IPv4 destinations are handled; dynamic BPF code generation is the core mechanism to study.
