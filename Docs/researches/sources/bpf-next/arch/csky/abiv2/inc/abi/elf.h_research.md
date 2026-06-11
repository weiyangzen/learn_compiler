# Research: sources/bpf-next/arch/csky/abiv2/inc/abi/elf.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/inc/abi/elf.h`
- Purpose: ABI v2 core-dump register serialization layout.
- Key symbols: `ELF_CORE_COPY_REGS` includes base regs plus `exregs[]` and `tls`.
- Dependencies/integration: debugger/core-file ABI.
- Risks: larger register file means ordering mistakes are easy and externally visible.
- Study notes: compare with v1 to understand pt_regs expansion in ABI v2.
