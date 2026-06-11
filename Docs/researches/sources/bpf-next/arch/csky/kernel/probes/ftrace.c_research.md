# Research: sources/bpf-next/arch/csky/kernel/probes/ftrace.c

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/ftrace.c`
Hooks kprobes into ftrace callsites. `kprobe_ftrace_handler` resolves whether the probe is at `ip` or `ip - MCOUNT_INSN_SIZE`, sets up `current_kprobe`, runs pre/post handlers, and emulates a NOP advance; `arch_prepare_kprobe_ftrace` marks the probe as not needing an instruction slot. Integration role is fast-path probing of ftrace sites; risk is recursion/missed-probe accounting and the special handling when LR-saving prologues shift the effective probe address.
