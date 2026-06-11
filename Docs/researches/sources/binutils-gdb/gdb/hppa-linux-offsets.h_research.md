# Research: sources/binutils-gdb/gdb/hppa-linux-offsets.h

Source group: `group-000316-3771bd278eed`
Grouped report: `Docs/researches/groups/group-000316-3771bd278eed_research.md`

## `sources/binutils-gdb/gdb/hppa-linux-offsets.h`
- Purpose: centralizes Linux HPPA `struct pt_regs` field offsets used by native ptrace register access.
- Important symbols: `PT_GR*`, `PT_FR*`, `PT_SR*`, `PT_IA*`, `PT_CR27`, `PT_SAR`, `PT_IIR`, `PT_ISR`, `PT_IOR`.
- Dependencies/integration: every macro is `offsetof(struct pt_regs, ...)`, so this header binds GDB’s native code directly to kernel header layout from `<asm/ptrace.h>`.
- Risks: strongly ABI-sensitive; any kernel struct layout drift would silently break ptrace register access until regenerated or adjusted.
- Study notes: there is no logic here, but this header is the exact bridge between Linux kernel register structs and GDB regnum mappings.
