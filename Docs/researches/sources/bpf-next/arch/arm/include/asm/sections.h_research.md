# Research: sources/bpf-next/arch/arm/include/asm/sections.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/sections.h`
Purpose: declares ARM-specific linker section boundaries and helpers to test whether an address lies in entry/idmap text. Key symbols/config: `_exiprom`, `__idmap_text_*`, `__entry_text_*`, `in_entry_text()`, `in_idmap_text()`. Dependencies/integration: used by unwind/trap/stacktrace code; actual symbols come from linker script. Risks/study notes: address-range helpers rely on linker-script correctness.
