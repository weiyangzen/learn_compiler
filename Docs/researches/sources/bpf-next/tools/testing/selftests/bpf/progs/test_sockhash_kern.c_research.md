# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockhash_kern.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockhash_kern.c`
- Purpose/integration: thin specialization wrapper that builds the shared sockmap test logic as a `BPF_MAP_TYPE_SOCKHASH` variant.
- Key symbols/deps/risks: defines `TEST_MAP_TYPE` and omits `SOCKMAP`, then includes [`test_sockmap_kern.h`](sources/bpf-next/tools/testing/selftests/bpf/progs/test_sockmap_kern.h); behavior is almost entirely header-driven.
