# Research: sources/bpf-next/arch/csky/include/asm/Kbuild

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/Kbuild`
- Purpose: generated/generic ASM header mapping for csky.
- Key symbols: `syscall-y := syscall_table_32.h`; `generic-y` list for many asm headers.
- Dependencies/integration: controls exported `asm/` header generation/symlink behavior in the kernel build.
- Risks: missing entries break include resolution.
- Study notes: useful for seeing which facilities reuse asm-generic implementations.
