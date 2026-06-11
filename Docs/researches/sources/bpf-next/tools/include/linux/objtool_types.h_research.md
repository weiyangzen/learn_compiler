# Research: sources/bpf-next/tools/include/linux/objtool_types.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/objtool_types.h`
Purpose: ABI-visible unwind and annotation type definitions shared with asm/inline asm and objtool-related consumers. Important symbols: `struct unwind_hint`, `UNWIND_HINT_TYPE_*`, and `ANNOTYPE_*`. Dependencies/integration: includes `linux/types.h` for non-assembly builds; comments tie the constants to ORC unwind metadata generation. Risk/study note: field layout and numeric constants are tooling ABI and must stay synchronized with objtool/kernel readers.
