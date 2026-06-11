# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale1.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_verif_scale1.c`
- Purpose/integration: verifier scale test that invokes `jhash()` 90 times in a large macro-expanded loop using `ATTR __attribute__((noinline))` from `test_jhash.h`.
- Key symbols/deps/risks: `balancer_ingress()` advances a byte offset and hashes 14-byte windows while checking bounds. The stress is code size/state explosion, not semantics.
