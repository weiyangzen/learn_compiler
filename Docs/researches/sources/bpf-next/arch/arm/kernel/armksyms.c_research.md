# Research: sources/bpf-next/arch/arm/kernel/armksyms.c

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/kernel/armksyms.c`
Purpose: exports ARM architecture helper symbols to loadable modules. Important symbols/config: broad `EXPORT_SYMBOL()` list for delay ops, checksum/string/io helpers, user-copy functions, libgcc/AEABI helpers, bitops, ftrace, phys/virt patching, and SMCCC entry points. Dependencies/integration: bridges core arch implementation to modules and compiler-generated runtime needs. Risks/study: exported symbol set reflects ABI expectations for modules; missing/conditional exports often explain module link failures.
