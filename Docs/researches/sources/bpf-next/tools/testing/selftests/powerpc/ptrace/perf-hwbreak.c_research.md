# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/perf-hwbreak.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/perf-hwbreak.c`
Purpose: large functional test for perf hardware watchpoints, including read/write modes, `exclude_user`, DAWR-sized ranges, systemwide mode, overlap behavior, and multiple simultaneous watchpoints. Important symbols/config: perf breakpoint attr helpers, `breakpoint_test()/dawr_supported()`, `runtestsingle()`, `runtest_dar_outside()`, multi-DAWR/systemwide helpers, and ptrace-based `get_nr_wps()`. Integration role: comprehensive perf-side breakpoint regression suite complementary to ptrace hwbreak tests. Risks/study notes: many helpers `exit()` on failure instead of returning through the harness, exact count assertions are sensitive to kernel semantics, and systemwide mode raises `RLIMIT_NOFILE`.
