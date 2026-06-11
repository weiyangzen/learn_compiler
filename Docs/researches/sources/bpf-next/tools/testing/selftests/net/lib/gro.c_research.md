# Research: sources/bpf-next/tools/testing/selftests/net/lib/gro.c

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/gro.c`
Raw-packet GRO conformance test generator/receiver covering data coalescing, TCP flags/options, IP header differences, fragmentation, encapsulation, large-packet limits, and a multi-flow capacity case. Core state is in globals like `proto`, `tcp_offset`, `total_hdr_len`, `testname`, `ipip`, `ip6ip6`, with send paths (`send_*`, `gro_sender()`) constructing exact Ethernet/IP/TCP frames and receive paths (`gro_receiver()`, `check_recv_pkts()`, `check_capacity_pkts()`) validating coalesced packet geometry. It depends on `PF_PACKET`, classic BPF socket filters, `SO_TXTIME`, explicit header checksum generation, and the small `ksft.h` ready-signal helper; integration is as a test binary driven by scripts that coordinate sender/receiver roles. Risks: intentional timing sensitivity and raw-frame assumptions make the suite inherently flaky on slow/busy systems; header-length math for extension headers/options is subtle and easy to regress. Study note: this file is less about TCP correctness than about proving kernel GRO flush/coalesce boundaries under carefully perturbed headers.
