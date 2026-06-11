# Research: sources/bpf-next/tools/include/linux/poison.h

Source group: `group-004419-4a0f10ed4d90`
Grouped report: `Docs/researches/groups/group-004419-4a0f10ed4d90_research.md`

## `sources/bpf-next/tools/include/linux/poison.h`
Purpose: debug poison pointer/byte constants reused by list, slab, timer, and related infrastructure. Important symbols: `LIST_POISON1/2`, `TIMER_ENTRY_STATIC`, `PAGE_POISON`, `TAIL_MAPPING`, slab poison bytes, `MUTEX_DEBUG_*`, and other subsystem-specific sentinels, with `POISON_POINTER_DELTA` gated by `CONFIG_ILLEGAL_POINTER_VALUE`. Dependencies/integration: `list.h` relies on the poison pointers; many other values mirror kernel debug conventions. Risk/study note: this header assumes config/constant helpers such as `_AC` are already available from prior includes.
