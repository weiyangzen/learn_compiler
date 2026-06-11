# Research: sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_queue.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/nfnetlink_queue.h`
Purpose: NFQUEUE packet/verdict/configuration ABI. Important symbols: packet/verdict/config structs, `NFQA_*` attrs, queue config flags, skb-info flags; depends on `nfnetlink.h`. Integration role: userland queue handlers receive packets and return verdicts, optionally with mark/conntrack/security metadata; risks/study notes: packed headers and evolving flags (`GSO`, `SECCTX`, `UID_GID`) must be version-aware.
