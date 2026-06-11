# Research: sources/bpf-next/kernel/module/livepatch.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/livepatch.c`
- Purpose: preserve ELF metadata needed by livepatch modules after normal init-memory teardown.
- Important symbols: `copy_module_elf()`, `free_module_elf()`.
- Behavior: deep-copies the ELF header, section header table, and section-name strings into `mod->klp_info`, records the symbol-table section index, and repoints that section’s `sh_addr` at the permanent `core_kallsyms.symtab`.
- Dependencies/integration: used only under `CONFIG_LIVEPATCH`; called from `main.c` after sysfs setup and freed on module teardown.
- Risks/study notes: this file explains why livepatch modules need more persistent metadata than ordinary modules.
