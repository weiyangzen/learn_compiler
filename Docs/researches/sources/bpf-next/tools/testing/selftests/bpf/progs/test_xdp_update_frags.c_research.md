# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_update_frags.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_update_frags.c`
- Purpose/integration: XDP fragments update test using `bpf_xdp_load_bytes()` and `bpf_xdp_store_bytes()` across fragment boundaries.
- Key symbols/deps/risks: `xdp_adjust_frags()` reads an offset from the first 4 packet bytes, loads 16 bytes from that offset, checks `0xaa` markers, rewrites them to `0xbb`, and returns `XDP_PASS`. It is entirely marker/protocol driven, so malformed offsets are expected failure cases.
