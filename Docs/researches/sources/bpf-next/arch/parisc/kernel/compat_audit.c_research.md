# Research: sources/bpf-next/arch/parisc/kernel/compat_audit.c

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/kernel/compat_audit.c`
Purpose: exports compat 32-bit syscall audit class tables.

Important symbols/configuration:
- Defines `parisc32_{dir,chattr,write,read,signal}_class[]` from generic audit fragments.

Dependencies/integration:
- Registered by `audit.c` when `CONFIG_COMPAT` is enabled.

Risks/study notes:
- Pure data object file; depends entirely on generic include fragments matching 32-bit syscall numbering.
