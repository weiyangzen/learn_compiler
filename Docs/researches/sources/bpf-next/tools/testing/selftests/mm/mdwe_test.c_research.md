# Research: sources/bpf-next/tools/testing/selftests/mm/mdwe_test.c

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/mdwe_test.c`
- Purpose/integration: harness-based ABI test for MDWE (`PR_SET_MDWE` / `PR_GET_MDWE`), covering invalid flag combinations, one-way flag transitions, inheritance across `fork()`, and executable map/mprotect restrictions.
- Key points: `FIXTURE_VARIANT(consecutive_prctl_flags)` models allowed/forbidden sequential flag updates, `FIXTURE_VARIANT(mdwe)` models enabled/forked/inherited states, and `arm64_BTI` checks that BTI permission changes remain allowed; dependencies are `linux/prctl.h`, `linux/mman.h`, `kselftest_harness.h`, and arm64 `HWCAP2_BTI` when relevant; risks/study notes: behavior is strongly kernel- and arch-specific, and the forked fixture exits the parent with the child status, so process structure is part of test control flow.
