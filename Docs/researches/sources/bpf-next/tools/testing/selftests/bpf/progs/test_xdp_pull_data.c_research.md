# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_pull_data.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_pull_data.c`
- Purpose/integration: XDP fragments test covering `bpf_xdp_pull_data()` and some size reporting.
- Key symbols/deps/risks: globals `xdpf_sz`, `sinfo_sz`, `data_len`, `pull_len`; `xdp_find_sizes()` records frame/shared-info sizes, and `xdp_pull_data_prog()` validates initial linear length, pulls more data, then checks a byte at offset `1024`. Behavior assumes test packets/fragments are arranged so that byte should become readable and equal `0xbb`.
