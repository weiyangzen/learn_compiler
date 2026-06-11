# Research: sources/bpf-next/arch/s390/kernel/ftrace.c

Source group: `group-000867-903049a48928`
Grouped report: `Docs/researches/groups/group-000867-903049a48928_research.md`

## `sources/bpf-next/arch/s390/kernel/ftrace.c`
- s390 dynamic ftrace backend: initializes NOP/trampoline sites, patches calls on architectures with or without sequential instruction replacement support, updates the active ftrace callback, and integrates function-graph tracing and kprobes-on-ftrace.
- Important symbols are `struct ftrace_insn`, trampoline generation helpers, `ftrace_make_call()`, `ftrace_make_nop()`, `ftrace_modify_call()`, `ftrace_graph_func()`, and `kprobe_ftrace_handler()`. Dependencies include text patching, cache flush/synchronization, module trampoline storage, speculation settings, and `entry.h`; the main risks are instruction-byte expectations, 8-byte alignment, and live code modification correctness.
