# Research: sources/bpf-next/arch/x86/include/asm/orc_types.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/orc_types.h`
- Purpose: defines ORC unwind register/type encodings and the packed `struct orc_entry`.
- Key symbols/config: `ORC_REG_*`, `ORC_TYPE_*`, `struct orc_entry { sp_offset, bp_offset, sp_reg, bp_reg, type, signal }`.
- Dependencies/integration: consumed by objtool-generated ORC tables and the in-kernel unwinder.
- Risks: packed bitfields and endian-conditional layout are on-disk/in-section format; any change is format-breaking.
- Study notes: comments explain ORC as a simplified DWARF CFI model. `PREV_SP` and `UNDEFINED` are the conceptual anchors.
