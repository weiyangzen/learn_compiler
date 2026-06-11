# Research: sources/bpf-next/arch/openrisc/kernel/vmlinux.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/kernel/vmlinux.h`
- Purpose: tiny header exposing initrd linker symbols.
- Important symbols: `__initrd_start`, `__initrd_end` under `CONFIG_BLK_DEV_INITRD`.
- Dependencies/integration: used by setup code for reserving/reporting initrd.
- Risks/study notes: pure declaration shim.
