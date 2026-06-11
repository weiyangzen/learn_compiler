# Research: sources/bcc/examples/networking/tc_perf_event.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/tc_perf_event.py`
- Purpose: tc example showing `perf_submit_skb()` to export packet payload plus metadata to user space.
- Key symbols/config: embedded program filters IPv6 ICMPv6 on egress and writes a magic value plus skb bytes to `skb_events`; Python callback reconstructs a struct with trailing raw packet data and prints echo requests.
- Integration/risk/study notes: assumes fixed offsets into the emitted raw packet for IPv6 headers and ICMP type; this is an ABI teaching example for perf-buffer packet export.
