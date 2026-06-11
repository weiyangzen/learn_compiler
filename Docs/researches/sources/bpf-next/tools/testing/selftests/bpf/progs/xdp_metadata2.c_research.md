# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_metadata2.c

Source group: `group-004602-c6323a0418c9`
Grouped report: `Docs/researches/groups/group-004602-c6323a0418c9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/xdp_metadata2.c`
- Purpose: `freplace` companion program that calls an XDP metadata helper to prove replacement-hook execution does not crash.
- Key symbols: global `called`; `freplace_rx` invokes `bpf_xdp_metadata_rx_hash` and returns `XDP_PASS`.
- Dependencies/integration: attached as `freplace/rx`, so it depends on another program named `rx` being replaceable.
- Risks/study notes: intentionally tiny; more of a stability probe than a semantic test.
