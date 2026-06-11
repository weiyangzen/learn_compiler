# Research: sources/bcc/libbpf-tools/tcprtt.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/tcprtt.bpf.c`
eBPF histogrammer for TCP smoothed RTT sampled at `tcp_rcv_established`. It filters by ports and by either IPv4 or IPv6 addresses, optionally keys histograms by local or remote address, and can accumulate extension stats (`latency`, `cnt`) for averages. The most interesting implementation detail is the manual volatile IPv6 comparison helpers, which avoid the compiler optimizing away rodata checks.
