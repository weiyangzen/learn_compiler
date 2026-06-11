# Research: sources/bpf-next/arch/arm/include/asm/system_info.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/system_info.h`
Purpose: exports basic system identity fields and CPU architecture numbering. Key symbols/config: `CPU_ARCH_*` enum-like macros, globals like `system_rev`, `system_serial*`, and `cpu_architecture()`. Dependencies/integration: queried by feature gates such as W^X support. Risks/study notes: architecture constants are ARM-specific historical numbering, not Linux generic CPU IDs.
