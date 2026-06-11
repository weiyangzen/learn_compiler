# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_pt_regs.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/task_pt_regs.c`
- Purpose: verifies `bpf_task_pt_regs`-style register access by comparing captured current task regs to uprobe context regs.
- Important symbols: `trigger_func()` is the self-uprobe target; `get_uprobe_offset()` resolves its offset; after triggering, the test checks `bss->uprobe_res == 1` and bytewise equality of `current_regs` vs `ctx_regs`.
- Dependencies: `test_task_pt_regs.skel.h`, uprobe attach API on `/proc/self/exe`.
- Integration role: focused attach-and-trigger test for task-register helper correctness.
- Risks/study notes: comparison is raw `memcmp`, so any arch-specific padding/layout mismatch would fail even if semantically acceptable.
