# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/helper_restricted.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/helper_restricted.c`
Purpose: verifies a collection of helper-restricted programs all fail to load when autoloaded. Important logic is the loop over `test->skeleton->prog_cnt`, enabling all programs, then asserting `test_helper_restricted__load()` fails. Dependencies: `test_helper_restricted.skel.h` and skeleton metadata. Risks/study notes: `prog_i` is not actually used to select individual programs, so the loop mostly repeats the same load-fail scenario `prog_cnt` times.
