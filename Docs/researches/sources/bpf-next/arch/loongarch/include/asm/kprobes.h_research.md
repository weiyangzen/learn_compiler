# Research: sources/bpf-next/arch/loongarch/include/asm/kprobes.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/kprobes.h`
Architecture kprobes interface and per-probe/per-CPU state. It defines `MAX_INSN_SIZE`, instruction-slot icache flushing, `kprobe_opcode_t`, `arch_specific_insn`, `prev_kprobe`, `kprobe_ctlblk`, and declares the breakpoint/singlestep/fault handlers. Integration is dynamic instrumentation built on `inst.h` and `cacheflush.h`; study note is that only up to two instructions are modeled per slot.
