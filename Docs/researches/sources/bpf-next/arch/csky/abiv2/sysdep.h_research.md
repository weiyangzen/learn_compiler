# Research: sources/bpf-next/arch/csky/abiv2/sysdep.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/abiv2/sysdep.h`
- Purpose: small assembly tuning header for C-SKY optimized string routines.
- Key symbols/config: `LABLE_ALIGN`, `PRE_BNEZAD`, `BNEZAD`; CK860 gets 16-byte alignment and `bnezad`, others emulate with `subi` + `bnez`.
- Dependencies/integration: included by multiple assembly string/memory files.
- Risks: typoed macro name `LABLE_ALIGN` is intentional/public inside this subset, so dependent files must match it.
- Study notes: encapsulates CPU-specific branch-loop scheduling.
