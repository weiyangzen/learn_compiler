# Research: sources/bpf-next/arch/loongarch/include/asm/inst.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/inst.h`
Large instruction-encoding and instruction-simulation support header. It enumerates many opcode spaces, defines bitfield structs for instruction formats, the `union loongarch_instruction`, predicates for break/PC/branch/stack patterns, emission helpers (`emit_*`/`larch_insn_gen_*`), and declarations for patching/simulation/unaligned emulation. Integration is kprobes, ftrace, text patching, trap emulation, and KVM; the main risks are bitfield-layout dependence and caller responsibility for immediate-range validation.
