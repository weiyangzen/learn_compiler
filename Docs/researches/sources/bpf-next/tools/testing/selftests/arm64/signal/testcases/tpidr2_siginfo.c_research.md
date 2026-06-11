# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/tpidr2_siginfo.c

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/testcases/tpidr2_siginfo.c`
- Purpose/role: checks whether `TPIDR2_MAGIC` is present in signal frames exactly when SME exists, and whether the captured value matches the live register at signal time.
- Key symbols/deps/risks: `get_tpidr2()` reads `S3_3_C13_C0_5`; `tpidr2_present()` combines auxv gating with sigframe inspection. Study note: the comment explicitly acknowledges libc ownership of TPIDR2, so the value comparison is timing-sensitive by design.
