# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_conntrack_helper.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_conntrack_helper.sh`
Purpose: tests nftables-based conntrack helper assignment for FTP, and also checks legacy auto-assignment. Important flow is per-family ruleset loading with `ct helper ftp`, `test_helper()` driving IPv4/IPv6 TCP connections, and `check_for_helper()` querying conntrack entries for `helper=ftp`. Dependencies: `nft`, `conntrack`, `socat`, helper sysctl `net.netfilter.nf_conntrack_helper`. Risks/study notes: dual-stack coverage is conditional, and pass/fail flips depending on whether the scenario is manual assignment or auto-assign.
