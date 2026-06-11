# Research: sources/bpf-next/tools/testing/selftests/arm64/signal/Makefile

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/signal/Makefile`
- Purpose/role: generic build driver for arm64 signal selftests, auto-discovering per-testcase binaries and linking each one with shared framework sources.
- Key symbols/deps/risks: `SRCS := $(filter-out testcases/testcases.c,...)`, `COMMON_SOURCES`, `COMMON_HEADERS`, and a secondary-expansion pattern rule compile each binary from `<test>.c` plus the framework. Integration role is important: every testcase is a standalone executable linked against the same wrapper/runtime.
