# Research: sources/bpf-next/include/linux/regulator/pfuze100.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/regulator/pfuze100.h`
Purpose: compact ID table for PFUZE100/PFUZE200/PFUZE3000/PFUZE3001 regulator instances. Important symbols are the per-chip regulator index constants like `PFUZE100_SW1AB`, `PFUZE3001_VLDO4`, and the maximum count `PFUZE100_MAX_REGULATOR`; there are no register definitions or structs here. Integration role is to keep regulator descriptor arrays and board-specific references aligned with stable numeric IDs inside PFUZE-family drivers. Risk is mostly maintenance: IDs are chip-specific but similarly named, so reusing the wrong enum block would shift indices rather than fail loudly.
