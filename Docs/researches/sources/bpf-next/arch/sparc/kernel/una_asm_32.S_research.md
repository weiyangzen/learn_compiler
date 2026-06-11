# Research: sources/bpf-next/arch/sparc/kernel/una_asm_32.S

Source group: `group-000893-ec053a4a6885`
Grouped report: `Docs/researches/groups/group-000893-ec053a4a6885_research.md`

## `sources/bpf-next/arch/sparc/kernel/una_asm_32.S`
- Purpose: fast assembly helpers for handling 32-bit kernel unaligned integer loads/stores by bytewise emulation.
- Important symbols/config: `__do_int_store`, `do_int_load`, `retl_efault`, and explicit `__ex_table` entries for every faultable byte access.
- Dependencies/integration: called from `unaligned_32.c`; exception-table fixups convert access faults into `-EFAULT` instead of recursive traps.
- Risks/study notes: semantics are big-endian byte assembly/disassembly, and size handling is limited to the cases the C decoder emits. The extable mapping is the key reason these helpers are safe in fault-prone kernel paths.
