# Research: sources/bpf-next/tools/testing/selftests/timers/Makefile

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/Makefile`
Purpose: build manifest dividing “safe” timers tests from destructive ones that change system time or need elevated privileges. Important configuration is `TEST_GEN_PROGS`, `DESTRUCTIVE_TESTS`, `TEST_GEN_PROGS_EXTENDED`, shared `LDLIBS += -lrt -lpthread -lm`, and custom target `run_destructive_tests`. Integration role: organizes the classic timers selftest suite and makes risky tests opt-in. Risks/study notes: the distinction is operationally important; several binaries here are not safe for ordinary CI or shared systems.
