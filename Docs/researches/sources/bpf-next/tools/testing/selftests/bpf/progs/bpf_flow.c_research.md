# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_flow.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_flow.c`
Custom flow dissector with tail-call program array `jmp_table`, protocol parsers for IPv4/IPv6/GRE/VLAN/MPLS, and state export through `last_dissection`. It is a dense integration test of flow-dissector contexts, tail calls, header parsing, encapsulation flags, and fragmentation behavior; main risks are bounds/offset handling and intentional fallback/drop semantics.
