# Research: sources/bpf-next/arch/arm/include/asm/uprobes.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/uprobes.h`
Purpose: ARM-specific uprobes opcode and per-probe/per-task state definitions. Key symbols/config: instruction-size constants, ARM software-breakpoint opcodes, `struct arch_uprobe_task`, `struct arch_uprobe` with handlers, IXOL storage, and embedded decoded probe instruction state `asi`. Dependencies/integration: used by uprobes execution-out-of-line and single-step logic. Risks/study notes: breakpoint opcode is stored in memory-endian form via `__opcode_to_mem_arm()`; `simulate` and `pcreg` indicate some instructions are emulated rather than single-stepped.
