# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fsession_test.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fsession_test.c`
Purpose: validates “function session” attach/load behavior, reattach after detach, and session-cookie handling. Core logic lives in `check_result()`, which test-runs `skel->progs.test1` and asserts every 64-bit BSS slot became `1`; `test_fsession_cookie()` selectively disables `test6` autoload. Dependencies: `fsession_test.skel.h` and `bpf_prog_test_run_opts()`. Risks/study notes: the blanket BSS scan assumes the layout only contains result counters, so changes to skeleton BSS shape would affect this test.
