# Research: sources/bpf-next/arch/s390/include/asm/kprobes.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/kprobes.h`
Defines s390 kprobes instruction model. It declares breakpoint encoding (`0x0002`), fixup classification constants, probe validation helpers, and under `CONFIG_KPROBES` exposes arch-specific instruction copies, per-CPU kprobe control block state, fault handling, and slot semantics. Integration is with ptrace/task-stack/ctlreg save-restore; risks are instruction-length/fixup correctness on variable-format s390 opcodes and precise interrupt/control-register restoration.
