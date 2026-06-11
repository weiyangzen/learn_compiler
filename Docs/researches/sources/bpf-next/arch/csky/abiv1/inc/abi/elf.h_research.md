# Research: sources/bpf-next/arch/csky/abiv1/inc/abi/elf.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv1/inc/abi/elf.h`
- Purpose: ABI v1 core-dump register serialization layout.
- Key symbols: `ELF_CORE_COPY_REGS`.
- Dependencies/integration: maps `struct pt_regs` into GDB-expected `pr_reg[]` ordering.
- Risks: ordering is ABI/debugger contract; any `pt_regs` layout misunderstanding breaks core files.
- Study notes: minimal but ABI-sensitive.
