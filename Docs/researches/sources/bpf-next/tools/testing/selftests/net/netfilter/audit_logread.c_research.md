# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/audit_logread.c

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/audit_logread.c`
Purpose: userspace helper that enables kernel audit netlink logging, receives `AUDIT_NETFILTER_CFG` records, normalizes them, and prints stable key/value summaries. Important symbols are `audit_recv`, `audit_send`, `audit_set`, `readlog`, and `cleanup`; it filters out volatile fields like `pid`, `comm`, `subj`, and strips sequence suffixes from `table=`. Dependencies: `NETLINK_AUDIT`, Linux audit headers, signals. Risks/study notes: no privilege checks beyond syscall failures, global `fd`, infinite read loop, and simplistic message parsing via `strtok`.
