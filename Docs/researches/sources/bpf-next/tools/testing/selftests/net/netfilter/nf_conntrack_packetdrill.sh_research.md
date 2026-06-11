# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nf_conntrack_packetdrill.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nf_conntrack_packetdrill.sh`
Purpose: runs a curated set of packetdrill conntrack regression scripts for both IPv4 and IPv6 in isolated namespaces. Important pieces are the `files` list, `run_packetdrill()` environment (`NFCT_IP_VERSION`, `iptables` vs `ip6tables`, MTU selection), and `run_one_test_file()`. Dependencies: `packetdrill`, conntrack modules, `iptables`/`ip6tables`, `tun`. Risks/study notes: correctness lives in external `.pkt` files not shown here; this script is orchestration only.
