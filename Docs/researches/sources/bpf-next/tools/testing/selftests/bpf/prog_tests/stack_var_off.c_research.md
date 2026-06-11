# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stack_var_off.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stack_var_off.c`
- Purpose: validates stack reads/writes performed with non-constant offsets inside a BPF probe.
- Important symbols: `test_stack_var_off()` loads/attaches the skeleton, seeds BSS inputs (`input[0]=2`, `input[1]=42`), triggers the probe via `usleep(1)`, and checks `probe_res`.
- Dependencies: `test_stack_var_off.skel.h` and BSS communication between userspace and the attached BPF program.
- Integration role: simple end-to-end probe test, using `test_pid` to avoid unintended triggering by unrelated tasks.
- Risks/study notes: timing-triggered probe activation is implicit; this is a narrow functional check and does not inspect intermediate stack state.
