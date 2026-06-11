# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/br_netfilter_queue.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/br_netfilter_queue.sh`
Purpose: stresses `br_netfilter` together with NFQUEUE while repeatedly flushing conntrack entries during broadcast traffic. Important flow is bridge topology setup inside an `unshare -n` context, nft queue rule installation, helper `./nf_queue -t 5`, and parallel `conntrack -F` during `ping -b -f`. Dependencies: `lib.sh`, `nft`, `conntrack`, `nf_queue` helper, `br_netfilter`. Risks/study notes: this is crash/taint oriented; it has little functional assertion beyond successful execution.
