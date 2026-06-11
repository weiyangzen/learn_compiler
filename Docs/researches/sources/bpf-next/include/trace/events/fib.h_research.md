# Research: sources/bpf-next/include/trace/events/fib.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fib.h`
- Purpose: single IPv4 FIB lookup tracepoint recording inputs and selected nexthop/gateway outcome.
- Important symbols/config: `TRACE_SYSTEM fib`; `fib_table_lookup` captures table id, flow keys (`flowi4_*`), TOS, scope, flags, ports for TCP/UDP, output device name, IPv4/IPv6 gateway, and lookup error.
- Dependencies/integration: uses `flowi4`, `fib_nh_common`, DSCP conversion helpers, netdevice naming, and IP address print formatters. It sits on the routing lookup hot path for debugging policy-routing and nexthop selection.
- Risks/study notes: trace output mixes IPv4 source/dest with possible IPv6 gateway storage; ports are only meaningful for TCP/UDP; string/device resolution happens at trace time. Study the `nhc` null/AF_INET/AF_INET6 branches since they define how missing routes are represented.
