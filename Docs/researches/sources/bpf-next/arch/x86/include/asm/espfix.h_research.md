# Research: sources/bpf-next/arch/x86/include/asm/espfix.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/espfix.h`
- Purpose: declarations for espfix64 support.
- Important symbols: per-CPU `espfix_stack`, `espfix_waddr`, `init_espfix_bsp()`, `init_espfix_ap()`.
- Dependencies/integration: only active under `CONFIG_X86_ESPFIX64`; otherwise AP init is stubbed.
- Risks/study notes: related to historical segment/IRET corner cases; header itself is just the interface.
