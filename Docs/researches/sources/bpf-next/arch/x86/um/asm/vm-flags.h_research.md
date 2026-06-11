# Research: sources/bpf-next/arch/x86/um/asm/vm-flags.h

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/um/asm/vm-flags.h`
Purpose: architecture-specific default VMA flags for UML x86. Important config: `VMA_DATA_DEFAULT_FLAGS` on 32-bit, `VMA_STACK_DEFAULT_FLAGS` on 64-bit. Integration role: affects mmap/stack VMA semantics. Risks/study notes: 32/64-bit defaults differ because 64-bit explicitly composes stack grow-down flags.
