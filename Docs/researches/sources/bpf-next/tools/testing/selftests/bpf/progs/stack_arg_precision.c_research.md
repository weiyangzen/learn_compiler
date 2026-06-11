# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_precision.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/stack_arg_precision.c`
Purpose: verifier precision-backtracking regression for stack args crossing a bpf-to-bpf call into a kfunc. The naked subprog loads incoming arg6 from `r11`, repackages a stack buffer plus size as outgoing args to `bpf_kfunc_call_stack_arg_mem`, and the top-level program uses a random branch to force precision tracking; many `__msg` lines pin expected verifier logs. Study note: this file is purely about verifier precision propagation, not runtime results.
