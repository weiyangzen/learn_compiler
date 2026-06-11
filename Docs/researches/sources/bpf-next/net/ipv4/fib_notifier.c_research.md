# Research: sources/bpf-next/net/ipv4/fib_notifier.c

Source group: `group-004063-848d5b7024cd`
Grouped report: `Docs/researches/groups/group-004063-848d5b7024cd_research.md`

## `sources/bpf-next/net/ipv4/fib_notifier.c`
Purpose: IPv4 wrapper around generic FIB notifier infrastructure. It sets AF-specific family/sequence behavior and provides per-net registration glue.

Important symbols/configuration: `call_fib4_notifier()` and `call_fib4_notifiers()` stamp `AF_INET`; `call_fib4_notifiers()` also increments `net->ipv4.fib_seq`; `fib4_seq_read()` combines IPv4 route sequence with rules sequence; `fib4_dump()` emits both rules and route state; `fib4_notifier_ops_template` defines notifier ops; `fib4_notifier_init()` / `fib4_notifier_exit()` manage per-net registration.

Dependencies: generic `fib_notifier` framework, fib rules dumping, route notification dump path (`fib_notify()`), net namespace IPv4 state.

Integration role: provides change sequencing and dump callbacks so listeners can subscribe to consistent IPv4 FIB/rule change streams. Other files call `call_fib4_notifiers()` for nexthop and route events.

Risks: correctness depends on monotonically updating `fib_seq` in sync with visible state changes; consumers likely rely on this for resync decisions. This file is thin, so most subtlety lives in the generic notifier layer and callers.

Study notes: treat it as the AF_INET adapter layer. The important detail is that rules sequence and route sequence are combined for a single IPv4 consistency token.
