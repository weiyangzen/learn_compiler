# Research: sources/bpf-next/samples/pktgen/pktgen_sample04_many_flows.sh

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/pktgen/pktgen_sample04_many_flows.sh`
- Purpose / key symbols: many-flow workload generator; sets `FLOWS` and `FLOWLEN`, randomizes source IPs over `198.18.0.0/15`, enables `IPSRC_RND` and `FLOW_SEQ`, and forbids `BURST`.
- Dependencies / integration / risks / study notes: depends on shared helpers plus pktgen flow-table support; integrates as a receiver-scale test that models many concurrent flows rather than raw single-flow throughput; main risk is workload explosion or unrealistic behavior if `FLOWS`/`FLOWLEN` are chosen poorly, and the script is IPv4-specific for randomized source space because `parse_addr` is hardcoded to an IPv4 CIDR.
