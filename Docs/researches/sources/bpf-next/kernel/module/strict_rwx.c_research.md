# Research: sources/bpf-next/kernel/module/strict_rwx.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/strict_rwx.c`
- Purpose: enforce final module page permissions and reject ELF sections with invalid write+execute flags.
- Important symbols: `module_enable_text_rox()`, `module_enable_rodata_ro()`, `module_enable_rodata_ro_after_init()`, `module_enable_data_nx()`, `module_enforce_rwx_sections()`, `module_mark_ro_after_init()`.
- Behavior: toggles permissions with `execmem_restore_rox()` or `set_memory_*()` depending on mapping type and `CONFIG_STRICT_MODULE_RWX`; tags selected sections like `.data..ro_after_init` and `__jump_table` with `SHF_RO_AFTER_INIT` for layout placement.
- Dependencies/integration: invoked during formation and after init in `main.c`.
- Risks/study notes: important security boundary. It assumes the section-classification and allocation logic in `main.c` are correct; otherwise permissions can be too weak or applied to the wrong ranges.
