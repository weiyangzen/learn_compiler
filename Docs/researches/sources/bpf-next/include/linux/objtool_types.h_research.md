# Research: sources/bpf-next/include/linux/objtool_types.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/objtool_types.h`
- Purpose: shared type and constant definitions for objtool-generated unwind and annotation metadata.
- Important symbols/config: C-visible `struct unwind_hint` plus numeric constants for unwind-hint types (`UNDEFINED`, `END_OF_STACK`, `CALL`, `REGS`, `FUNC`, `SAVE`, `RESTORE`) and annotation kinds (`ANNOTYPE_*`, `ANNOTYPE_DATA_SPECIAL`).
- Dependencies/integration: consumed by both inline/C/asm annotation sites and objtool’s build-time parsers to agree on section payload formats.
- Risks/study notes: the numeric values are effectively ABI between kernel build artifacts and objtool logic; changes must stay synchronized with tool-side readers.
