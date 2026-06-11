# Research: sources/bpf-next/tools/include/linux/linkage.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/linkage.h`
Purpose: minimal assembly/linkage macro set for tools. Important symbols: `SYM_FUNC_START`, `SYM_FUNC_END`, `SYM_DATA_START`, `SYM_DATA_START_LOCAL`, `SYM_DATA_END`, plus inclusion of `export.h`. Integration role: enough for shared asm snippets and headers such as `cfi_types.h`. Risk/study note: this is far smaller than the real kernel linkage API.
