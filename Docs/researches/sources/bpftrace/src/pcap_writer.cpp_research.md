# Research: sources/bpftrace/src/pcap_writer.cpp

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/pcap_writer.cpp`
Purpose: wraps libpcap dump writing for packet output, with a stubbed no-libpcap fallback behind `#ifdef HAVE_LIBPCAP`. Important symbols: `PCAPwriter::open`, `close`, `write`, `pcap_open_dead`, `pcap_dump_open`, and nanosecond-to-`pcap_pkthdr` timestamp conversion via `NSEC_PER_SEC`/`NSEC_PER_USEC`. Dependencies: libpcap ABI when enabled, otherwise only the class interface. Integration: provides optional runtime packet capture file emission without making the rest of the code conditional on libpcap presence. Risks/study notes: `close()` assumes `pd_`/`pdumper_` are valid and the timestamp resolution is truncated to microseconds because classic pcap headers use `tv_usec`.
