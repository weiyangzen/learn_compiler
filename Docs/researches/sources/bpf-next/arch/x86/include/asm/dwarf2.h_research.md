# Research: sources/bpf-next/arch/x86/include/asm/dwarf2.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/dwarf2.h`
- Purpose: assembly-only convenience macros for emitting DWARF CFI directives.
- Important symbols: `CFI_*` aliases and `.cfi_sections` policy choosing `.debug_frame` or both `.eh_frame`/`.debug_frame` for vDSO.
- Dependencies/integration: intended only for pure assembly; warns otherwise.
- Risks/study notes: emitted unwind section choice affects offline debug info and vDSO runtime unwinding.
