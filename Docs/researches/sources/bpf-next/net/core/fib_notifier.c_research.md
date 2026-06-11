# Research: sources/bpf-next/net/core/fib_notifier.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/fib_notifier.c`
- Purpose: per-network-namespace FIB notifier infrastructure, letting clients register for consistent dumps plus subsequent route/rule change notifications.
- Main structures: per-net `fib_notifier_net` containing a list of `fib_notifier_ops` providers and an `atomic_notifier_head fib_chain`.
- Provider side: `fib_notifier_ops_register()` duplicates and registers provider ops per namespace; each provider contributes `fib_seq_read()` and `fib_dump()` implementations and is protected by module refs during use.
- Consumer side: `register_fib_notifier()` repeatedly snapshots summed provider sequence numbers, runs provider dumps, and only registers the notifier permanently if the sum is unchanged; retries up to `FIB_DUMP_MAX_RETRIES`.
- Integration role: provides a consistency layer for netlink-like consumers that need an initial dump plus no missed updates, without baking family-specific logic into every FIB provider.
- Dependencies: pernet subsystem registration, atomic notifier chains, RCU-protected provider lists, and provider-owned module references.
- Risks/study notes: consistency is best-effort with bounded retries, so heavy route churn can still return `-EBUSY`. The summed sequence approach assumes provider `fib_seq_read()` values are monotonic and meaningful when aggregated.
