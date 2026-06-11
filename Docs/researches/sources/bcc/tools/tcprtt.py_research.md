# Research: sources/bcc/tools/tcprtt.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcprtt.py`
- Purpose: summarizes TCP smoothed RTT (`srtt_us`) as histograms, optionally grouped by local or remote address and optionally with an average-extension map.
- Important symbols: histogram `hist_srtt` keyed by `{addr,slot}` and auxiliary `latency` map keyed by `addr`; `trace_tcp_rcv()` samples `tcp_sock->srtt_us >> 3` on `tcp_rcv_established`.
- Dependencies/config: many inline filters for ports, addresses, and family; optional milliseconds conversion, timestamped interval loop, and average extension.
- Integration role: passive RTT observer sampling established-connection receive path.
- Risks/study notes: address-grouped mode stores `addr` as `u64` and prints with IPv4 formatting, so “by address” aggregation is effectively IPv4-centric even though family filters allow IPv6 traffic; averages are interval-local because `latency` is cleared after each print.
