# Research: sources/bpf-next/include/net/fib_notifier.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/fib_notifier.h`
Purpose: generic FIB event notification framework. Important symbols: `struct fib_notifier_info`, `enum fib_event_type`, `struct fib_notifier_ops`, and register/call helpers. Dependencies/integration: route/rule/nexthop/VIF publishers use it to notify listeners, with family-specific dump/sequence support. Risks/study notes: notifier ops are RCU-owned and module-backed; consumers need to understand per-family sequencing to do consistent dumps vs incremental updates.
