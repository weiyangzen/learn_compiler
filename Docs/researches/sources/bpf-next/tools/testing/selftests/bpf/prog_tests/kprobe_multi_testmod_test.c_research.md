# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kprobe_multi_testmod_test.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/kprobe_multi_testmod_test.c`
Purpose: exercises kprobe_multi against module symbols rather than vmlinux symbols. Important symbols are `ksyms = load_kallsyms_local()`, `test_testmod_attach_api_*()`, and BSS counters `kprobe_testmod_test*_result` / `kretprobe_testmod_test*_result`. Dependencies: `kprobe_multi.skel.h`, local kallsyms helpers, and `trigger_module_test_read(1)`. Risks/study notes: success depends on module symbol visibility and test module presence.
