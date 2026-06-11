# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_misaligned_sp.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/fake_sigreturn_misaligned_sp.c`
- Purpose/role: checks kernel rejection of sigreturn from a deliberately misaligned SP.
- Key symbols/deps/risks: acquires a real `ucontext_t`, then calls `fake_sigreturn(&sf, sizeof(sf), 3)` to add 3 bytes of SP misalignment. This test is pure stack/ABI validation rather than record-content validation.
