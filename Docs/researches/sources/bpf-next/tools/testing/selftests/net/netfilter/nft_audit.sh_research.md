# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_audit.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_audit.sh`
Purpose: validates that nftables operations generate expected audit log summaries. Important flow is starting `./audit_logread`, `do_test()` diffing normalized logs against expected lines, and broad coverage of add/reset/delete/flush operations for tables, chains, rules, sets, elements, counters, and quotas. Dependencies: `nft` with `reset` support, audit netlink availability, helper binary. Risks/study notes: precise expected `entries=` counts make it sensitive to audit behavior changes; it skips if `auditd` is running to avoid interference.
