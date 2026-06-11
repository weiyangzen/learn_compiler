# Research: sources/bpf-next/arch/loongarch/include/asm/ftrace.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/ftrace.h`
Architecture hooks for function tracing. It defines PLT slots, `MCOUNT_INSN_SIZE`, dynamic-ftrace init/call adjustment, register extraction for ftrace-with-args, graph tracing entry, and direct-call register placement through `t1` (`regs[13]`). Integration is with generic ftrace/kprobe tooling; study note is that register layout assumptions come from `pt_regs`.
