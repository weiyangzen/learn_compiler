# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_bpf.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_bpf.c`
- Purpose/integration: minimal TC and TCX attachability probes.
- Key symbols/deps/risks: `cls()` is a dummy `SEC("tc")` program; `pkt_ptr()` in `SEC("tcx/ingress")` performs a simple IP-header bounds check. Coverage is on API/privilege model, not packet transformation.
