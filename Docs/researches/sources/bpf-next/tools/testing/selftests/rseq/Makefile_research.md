# Research: sources/bpf-next/tools/testing/selftests/rseq/Makefile

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/Makefile`
Purpose: builds the `rseq` selftest shared library and a family of executable tests/benchmarks with different compile-time feature flags.

Important symbols/configuration: generates `librseq.so` plus normal and extended programs; special rules add `BUILDOPT_RSEQ_PERCPU_MM_CID`, `BENCHMARK`, and `RSEQ_COMPARE_TWICE` variants. `CLANG_FLAGS += -no-integrated-as` is enabled for clang.

Dependencies/integration: includes `../lib.mk`, links with `-lpthread -ldl`, and sets `-Wl,-rpath=./` so binaries can find the just-built `librseq.so`.

Risks: relative rpath assumes execution from the build/output directory. The library/executable split means runtime linkage is part of test correctness.

Study notes: this Makefile is heavily parameterized because many rseq behaviors are compile-time specialization cases.
