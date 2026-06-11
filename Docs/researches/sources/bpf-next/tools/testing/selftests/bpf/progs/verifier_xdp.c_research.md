# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_xdp.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_xdp.c`
- Purpose: small XDP verifier checks for `ingress_ifindex` use and `bpf_xdp_store_bytes` with data sourced from a read-only map.
- Key symbols: `map_array_ro` with `BPF_F_RDONLY_PROG`; `xdp_using_ifindex_from_netdev`, `xdp_store_bytes_from_ro_map`.
- Dependencies/integration: XDP context offsets and helper `bpf_xdp_store_bytes`.
- Risks/study notes: validates that read-only map provenance still permits helper reads; useful tiny repro for XDP helper arg acceptance.
