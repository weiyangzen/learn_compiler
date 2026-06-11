# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_drop_prog.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_drop_prog.c`
- Purpose/integration: minimal sockmap program set used to test attach/plumbing where verdict always drops.
- Key symbols/deps/risks: declares three `BPF_MAP_TYPE_SOCKMAP` instances (`sock_map_rx`, `sock_map_tx`, `sock_map_msg`) but the only program returns `SK_DROP` unconditionally; behavior is deterministic and intentionally trivial.
