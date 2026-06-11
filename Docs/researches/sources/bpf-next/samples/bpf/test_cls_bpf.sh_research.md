# Research: sources/bpf-next/samples/bpf/test_cls_bpf.sh

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/test_cls_bpf.sh`
- Purpose: smoke-test script for TC classifier samples `parse_simple.o`, `parse_varlen.o`, and `parse_ldabs.o`.
- Key pieces: creates a temporary veth pair, attaches each object/section to ingress `clsact`, drives packets with `pktgen_bench_xmit_mode_netif_receive.sh`, then reads drop counters from `tc -s qdisc show`.
- Integration/risk/study notes: depends on sibling pktgen tooling and root privileges; it treats any nonzero drop count as success without deeper validation; cleanup is minimal and assumes a clean environment.
