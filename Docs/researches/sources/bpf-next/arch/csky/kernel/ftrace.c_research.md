# Research: sources/bpf-next/arch/csky/kernel/ftrace.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/ftrace.c`
Implements dynamic ftrace and function-graph patching for mixed 16/32-bit C-SKY instruction sequences. Key helpers are `make_jbsr`, `ftrace_modify_code`, `ftrace_make_call`, `ftrace_update_ftrace_func`, `prepare_ftrace_return`, and the stop-machine icache-sync path for CPUs lacking `CONFIG_CPU_HAS_ICACHE_INS`. It integrates with generic ftrace and graph tracing; main risks are instruction encoding correctness, branch-range handling, and making code patching globally visible on SMP.
