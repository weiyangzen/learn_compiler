# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_crash.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_crash.c`
- Purpose: regression test for timer-related crash scenarios across two map modes.
- Important symbols: `MODE_ARRAY`, `MODE_HASH`, `test_timer_crash_mode()`, `test_timer_crash()`. The BPF side is parameterized through `skel->bss->pid` and `skel->bss->crash_map`.
- Dependencies: `timer_crash.skel.h`, selftest subtest framework.
- Integration role: runs the same crash-regression scenario twice with different backing map choices.
- Risks: validation is mostly “does not crash / attach / survive brief execution”; there is little semantic checking beyond that.
- Study notes: very small harness; most interesting behavior is in the BPF program, with user space mainly selecting the mode and waiting briefly.
