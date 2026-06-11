# Research: sources/bpf-next/arch/arm/include/asm/probes.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/probes.h`
Purpose: architecture-private instruction-analysis object for kprobes/uprobes-style probing. Key symbols/config: `probes_opcode_t`, handler typedefs, `struct arch_probes_insn`, `MAX_STACK_SIZE`. Dependencies/integration: shared by ARM probes and uprobes machinery. Risks/study notes: `stack_space`/`register_usage_flags` express decoded instruction side effects; comments note unsupported probing of instructions with unbounded/complex stack effects.
