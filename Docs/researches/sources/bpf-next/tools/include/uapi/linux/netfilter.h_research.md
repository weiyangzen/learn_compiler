# Research: sources/bpf-next/tools/include/uapi/linux/netfilter.h

Source group: `group-004422-a89854e75da0`
Grouped report: `Docs/researches/groups/group-004422-a89854e75da0_research.md`

## `sources/bpf-next/tools/include/uapi/linux/netfilter.h`
Purpose: base Netfilter verdict, hook, protocol-family, and address-union definitions. Important symbols are verdict constants (`NF_DROP`, `NF_ACCEPT`, etc.), verdict encoding helpers/macros (`NF_QUEUE_NR`, `NF_DROP_ERR`), hook enums (`nf_inet_hooks`, `nf_dev_hooks`), protocol enums (`NFPROTO_*`), and `union nf_inet_addr`; dependencies are `linux/types.h`, `linux/compiler.h`, `linux/in.h`, and `linux/in6.h`. Integration role: this is the common ABI foundation included by protocol-specific netfilter headers and userspace queue/logging tooling. Risks/study notes: verdicts overload upper bits for aux data, so plain integer comparisons can be wrong unless masked with `NF_VERDICT_MASK`.
