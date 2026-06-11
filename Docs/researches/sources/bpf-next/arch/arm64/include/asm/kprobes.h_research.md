# Research: sources/bpf-next/arch/arm64/include/asm/kprobes.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kprobes.h`
- Purpose: arm64 kprobes ABI: per-CPU control state, trampoline declarations, and trap handlers for probes, single-step, and kretprobes.
- Key symbols/config: `MAX_INSN_SIZE` is 2, `__ARCH_WANT_KPROBES_INSN_SLOT` requests arch instruction slots, `struct kprobe_ctlblk` tracks current probe state and IRQ flags, and handlers are declared with `__kprobes`.
- Integration/risk/study: depends on generic kprobes plus `ptrace.h`, `percpu.h`, and `asm/probes.h`; correctness is tightly coupled to breakpoint decode/emulation elsewhere, so instruction-size and trampoline assumptions are the main study point.
