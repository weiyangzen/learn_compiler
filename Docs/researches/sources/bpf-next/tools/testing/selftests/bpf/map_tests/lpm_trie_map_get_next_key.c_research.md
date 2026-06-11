# Research: sources/bpf-next/tools/testing/selftests/bpf/map_tests/lpm_trie_map_get_next_key.c

Source group: `group-004577-5767d2d0caf8`
Grouped report: `Docs/researches/groups/group-004577-5767d2d0caf8_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/map_tests/lpm_trie_map_get_next_key.c`
Regression/stress test targeting `bpf_map_get_next_key()` on LPM trie under concurrency. It creates a trie containing every prefix length for a fixed key, then spawns up to eight threads repeatedly calling `get_next_key()` against the same cursor. Purpose is explicitly “kernel must not panic,” not semantic verification of returned keys. Study note: success criterion is absence of crashes/races rather than content assertions.
