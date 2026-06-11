# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/nft_interface_stress.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/nft_interface_stress.sh`
Purpose: tortures nftables netdevice notifier and flowtable device tracking by renaming interfaces continuously while traffic and nft monitoring/listing run concurrently. Important flow is generating many netdev chains and flowtables bound to `rc*`/`rs*`, background rename loops, `iperf3` throughput check, then wildcard device add/delete stress. Dependencies: `nft`, `iperf3`, namespaces, bridge-free routed topology, optional kmemleak debugfs. Risks/study notes: this is a kernel robustness test first; primary failure signals are taint, zero throughput, or kmemleak residue rather than logical packet assertions.
