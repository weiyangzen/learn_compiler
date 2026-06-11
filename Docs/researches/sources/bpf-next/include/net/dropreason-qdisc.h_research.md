# Research: sources/bpf-next/include/net/dropreason-qdisc.h

Source group: `group-003832-b879958b53c8`
Grouped report: `Docs/researches/groups/group-003832-b879958b53c8_research.md`

## `sources/bpf-next/include/net/dropreason-qdisc.h`
Purpose: qdisc-specific extension of drop reasons. Important symbols: `DEFINE_QDISC_DROP_REASON()`, `enum qdisc_drop_reason`, and reuse of `SKB_DROP_REASON_SUBSYS_QDISC` as the encoded base. Dependencies/integration: provides more precise diagnostics for TC/qdisc drops than the generic `SKB_DROP_REASON_QDISC_DROP`. Risks/study notes: `QDISC_DROP_UNSPEC` is intentionally zero for zero-initialized fields; values after that are offset into the subsystem namespace, so consumers must not treat them as plain contiguous core reasons.
