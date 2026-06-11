# Research: sources/bpf-next/include/net/fib_rules.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/fib_rules.h`
Purpose: generic policy-routing rules infrastructure. Important symbols: `struct fib_rule`, `struct fib_lookup_arg`, `struct fib_rules_ops`, rule refcount helpers, port-range helpers, registration/lookup/dump APIs, and indirect-call declarations for IPv4/IPv6 rule backends. Dependencies/integration: underpins `ip rule`-style policy routing, tying netlink parsing, flow dissection, table lookup, and notifier emission together. Risks/study notes: goto/ctarget handling, L3 master table override, and masked vs ranged port matching are easy correctness traps; rules are RCU/frefcount managed and backend ops must flush route caches after modification.
