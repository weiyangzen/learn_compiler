# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nf_nat_edemux.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nf_nat_edemux.sh`
Purpose: tests NAT source-port clash resolution for DNAT and REDIRECT cases when local ephemeral port space is artificially constrained to a single port. Important logic is persistent baseline connection on source port `10000`, DNAT of `10.96.0.1:443` to `192.168.1.1:5201`, extra REDIRECT rules to `5202/5203`, and conntrack state checks via `check_ctstate()`. Dependencies: `socat`, `iptables`, `conntrack`, namespaces. Risks/study notes: assumes specific conntrack tuple shapes and `ss` output; useful study point for “EDemux”/port reallocation behavior.
