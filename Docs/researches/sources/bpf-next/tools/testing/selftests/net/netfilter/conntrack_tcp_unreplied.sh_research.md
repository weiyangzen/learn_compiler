# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_tcp_unreplied.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/conntrack_tcp_unreplied.sh`
Purpose: checks that a pre-existing unreplied TCP conntrack entry can later be NAT-redirected and observed correctly before timeout. Important logic is generating repeated connects to a virtual IP, waiting until `conntrack -L` sees the unreplied entry, then loading a redirect rule to port `8080` and validating nft counters. Dependencies: `nft`, `conntrack`, `socat`, sysctl for `nf_conntrack_tcp_timeout_syn_sent`. Risks/study notes: heavily race-driven; correctness depends on synchronizing rule insertion with conntrack pickup.
