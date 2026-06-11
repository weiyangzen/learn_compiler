# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/proc.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/proc.c`
- Purpose: parser for `/proc/thread-self/net/{netstat,snmp,snmp6}` that turns kernel counters into queryable in-memory structures.
- Important symbols/config: linked-list `struct netstat` keyed by header name and per-header dynamic arrays of `struct netstat_counter`.
- Core implementation: `netstat_read_type()` parses paired header/value lines from `netstat` and `snmp`, while `snmp6_read()` handles the one-counter-per-line IPv6 format. Helpers then support lookup, diff printing, and single-counter fetches.
- Dependencies/integration: used by AO tests for netns-global counter assertions like `TCPAOGood`, `TCPAODroppedIcmps`, and ICMP statistics.
- Risks/study notes: parser assumes proc formatting remains stable; it intentionally reads `thread-self` instead of `/proc/net/*` so counters reflect the current thread’s netns rather than the thread-group leader’s netns.
