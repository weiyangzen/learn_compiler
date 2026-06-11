# Research: sources/bpf-next/tools/include/linux/export.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/export.h`
Purpose: tools-side stub for symbol export macros. Important symbols: `EXPORT_SYMBOL` and `EXPORT_SYMBOL_GPL`, both empty. Integration role: allows shared kernel sources to compile without module-export machinery. Risk/study note: export annotations are discarded entirely.
