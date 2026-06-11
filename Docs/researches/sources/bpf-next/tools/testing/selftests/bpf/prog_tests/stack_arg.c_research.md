# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stack_arg.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/stack_arg.c`
- Purpose: exercises new stack-argument support across global subprogs, async timer callbacks, bpf2bpf calls, and kfuncs.
- Important symbols: `run_subtest()` wraps `bpf_prog_test_run_opts`; `has_stack_arg` in rodata gates feature availability; distinct test groups verify scalar, pointer, dynptr, iterator, const-string, and timer argument passing.
- Dependencies: `stack_arg.skel.h`, `stack_arg_kfunc.skel.h`, `pkt_v4` input, and asynchronous timer completion via `usleep(50)`.
- Integration role: thin harness around skeleton programs whose return codes encode expected sums, with one BSS field (`timer_result`) used to validate async callback execution.
- Risks/study notes: timer verification is time-based rather than event-based; feature detection is entirely delegated to rodata from the BPF object; failures in one run reload a fresh skeleton rather than reusing state.
