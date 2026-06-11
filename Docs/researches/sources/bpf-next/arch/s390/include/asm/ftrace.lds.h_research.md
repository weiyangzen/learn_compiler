# Research: sources/bpf-next/arch/s390/include/asm/ftrace.lds.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/ftrace.lds.h`
Linker-script helper macros reserve text space for ftrace hotpatch trampolines, sized from `__start_mcount_loc`..`__stop_mcount_loc`. `FTRACE_HOTPATCH_TRAMPOLINES_SIZE()` rounds trampoline storage to mcount entry granularity, and `FTRACE_HOTPATCH_TRAMPOLINES_TEXT` emits aligned linker symbols only when `CONFIG_FUNCTION_TRACER` is enabled. Integration is purely build/link-time; study this together with module/ftrace hotpatch code because any size mismatch breaks runtime patch placement.
