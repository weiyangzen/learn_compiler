# Research: sources/bpf-next/include/uapi/linux/netfilter.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter.h`
- Purpose: Core Netfilter userspace ABI for hook verdicts, verdict encoding, hook numbers, protocol families, and generic IPv4/IPv6 address union.
- Important symbols/deps: Verdict constants `NF_DROP`..`NF_STOP`, encoding helpers `NF_QUEUE_NR()` and `NF_DROP_ERR()`, hook enums `nf_inet_hooks`/`nf_dev_hooks`, protocol family enum `NFPROTO_*`, and `union nf_inet_addr`.
- Integration/risk/study notes: Verdict values overload high bits with queue or errno payloads, which is central to many user/kernel interfaces; `NFPROTO_DECNET` is preserved only for userspace compatibility.
