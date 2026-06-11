# Research: sources/bpf-next/arch/arm/include/asm/ptdump.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/ptdump.h`
Purpose: ARM page-table dump/check interface, optionally with debugfs export. Key symbols/config: `addr_marker`, `ptdump_info`, `ptdump_walk_pgd()`, `ptdump_debugfs_register()`, `ptdump_check_wx()`, and `arm_debug_checkwx()`. Dependencies/integration: tied to `CONFIG_ARM_PTDUMP_CORE`, `CONFIG_ARM_PTDUMP_DEBUGFS`, and `CONFIG_ARM_DEBUG_WX`. Risks/study notes: W^X checking is wired through this header; `EFI_RUNTIME_MAP_END` is locally defined for debugfs reporting.
