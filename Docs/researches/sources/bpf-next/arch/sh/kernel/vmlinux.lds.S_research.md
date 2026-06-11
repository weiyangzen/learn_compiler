# Research: sources/bpf-next/arch/sh/kernel/vmlinux.lds.S

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/kernel/vmlinux.lds.S`
- Purpose: main SH kernel linker script controlling virtual layout, special sections, and discard rules.
- Important symbols/config: start address derives from `PAGE_OFFSET`, `MEMORY_OFFSET`, `PHYSICAL_OFFSET`, `CONFIG_ZERO_PAGE_OFFSET`; exports `_text`, `_etext`, `_sdata`, `_edata`, `__init_begin/end`, `__bss_start/stop`, `_end`.
- Dependencies/integration: pulls in common SH linker macros (`HEAD_TEXT`, `EXCEPTION_TABLE`, `RO_DATA`, `RW_DATA`, `PERCPU_SECTION`, `DISCARDS`) and preserves `.exit.text` at link time because `__bug_table` may reference it.
- Risks/study notes: layout directly affects trap tables, fixmap assumptions, and boot mappings; `MEMORY_OFFSET` changes with `CONFIG_PMB`, so boot-time physical/virtual assumptions are split by config.
