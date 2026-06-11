# Research: sources/bcc/examples/networking/net_monitor.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/networking/net_monitor.py`
- Purpose: socket-filter example that aggregates packet counts by `(src_ip,dst_ip)` and prints them once per second.
- Key symbols/config: embedded C uses `packet_cnt` hash keyed by a packed `u64` of source/destination IPv4 addresses; accepts TCP/UDP/ICMP only and returns `-1` so packets are delivered to the raw socket.
- Integration/risk/study notes: user-space clears the map after each interval to report deltas; key packing is simple but endian-sensitive if reused elsewhere.
