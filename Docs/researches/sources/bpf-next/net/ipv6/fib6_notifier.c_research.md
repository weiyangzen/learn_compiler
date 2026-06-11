# Research: sources/bpf-next/net/ipv6/fib6_notifier.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/fib6_notifier.c`
- Purpose: IPv6 wrapper for generic FIB notifier infrastructure.
- Important symbols: `call_fib6_notifier()` / `call_fib6_notifiers()` stamp `AF_INET6`; `fib6_seq_read()` combines table and rule sequence numbers; `fib6_dump()` emits rules then tables; `fib6_notifier_init()` registers per-net notifier ops.
- Dependencies: generic fib notifier core, IPv6 FIB table/rule dump and sequence helpers, per-net namespace storage in `net->ipv6.notifier_ops`.
- Integration role: allows clients of the FIB notifier API to subscribe to IPv6 route/rule updates with correct family tagging and dump sequencing.
- Risks: sequencing correctness depends on summing both table and rule sequence sources; per-net init/exit must match registration lifecycle.
- Study notes: this is a thin adapter; the key behavior is the ordering of rule dump before table dump and the family assignment before generic notifier calls.
