# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_may_goto_1.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_may_goto_1.c`
Low-level tests for raw `may_goto` instruction translation and batching, using explicit `BPF_JCOND` encodings and `__xlated` expectations on x86_64/s390x/arm64. Important symbols are the three entrypoints with different offset batches and the expected expanded instruction streams. Integration role is translator/JIT frontend validation for a special jump opcode; risk is instruction expansion or hidden-state management changing across backends.
