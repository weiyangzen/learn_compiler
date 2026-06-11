# Research: sources/bpf-next/tools/testing/selftests/membarrier/membarrier_test_single_thread.c

Source group: `group-004633-46255d57cf29`
Grouped report: `Docs/researches/groups/group-004633-46255d57cf29_research.md`

## `sources/bpf-next/tools/testing/selftests/membarrier/membarrier_test_single_thread.c`
Purpose: single-threaded driver for membarrier tests.

Important symbols/configuration: `ksft_set_plan(18)`; explicitly checks registrations before and after full test sequence.

Dependencies: shared helper header and kselftest.

Integration role: baseline ABI coverage without threading complications.

Risks: as above, plan count depends on feature-dependent helper output.

Study notes: comparing registrations before/after confirms that successful registration commands persist across the process lifetime.
