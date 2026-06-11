# Research: sources/bpf-next/kernel/module/kdb.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/kdb.c`
- Purpose: KDB-side `lsmod` implementation.
- Important symbols: `kdb_lsmod()`.
- Behavior: iterates `modules`, skips `MODULE_STATE_UNFORMED`, prints per-memory-class sizes and base addresses, state, and dependency list from `source_list`; optionally includes refcount when unload is enabled.
- Dependencies/integration: compiled only with `CONFIG_KGDB_KDB`, using shared module list state from `main.c`.
- Risks/study notes: diagnostic-only, but it exposes the runtime memory layout model (`MOD_TEXT`, `MOD_RODATA`, `MOD_RO_AFTER_INIT`, `MOD_DATA`) clearly.
