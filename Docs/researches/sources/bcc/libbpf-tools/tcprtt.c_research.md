# Research: sources/bcc/libbpf-tools/tcprtt.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcprtt.c`
User-space CLI for RTT histograms. It parses interval/duration/timestamp/ms/port/address/per-address/extended modes, enforces “IPv4 filter xor IPv6 filter”, selects fentry or kprobe attachment, and periodically prints then clears the histogram map. Integration role is mostly histogram presentation via `print_log2_hist()` and address-key decoding in `print_map()`.
