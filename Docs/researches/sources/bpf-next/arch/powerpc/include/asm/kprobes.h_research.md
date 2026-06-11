# Research: sources/bpf-next/arch/powerpc/include/asm/kprobes.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kprobes.h`
PowerPC kprobes ABI/header glue. It defines instruction and optimized-probe metadata (`kprobe_opcode_t`, `arch_specific_insn`, `arch_optimized_insn`, `kprobe_ctlblk`, `prev_kprobe`), exported optprobe template symbols, and constants like `MAX_INSN_SIZE`, `MAX_OPTIMIZED_LENGTH`, and `RELATIVEJUMP_SIZE`. Dependencies include generic kprobes, ptrace/percpu/module support, `asm/probes.h`, and text patching; integration role is architecture-specific probe decoding, emulation, detour generation, and trap handling. Risk/study note: the comment typo around “eumulated” aside, `boostable`’s tri-state meaning is subtle and optimized-probe template offsets are effectively assembly/C ABI.
