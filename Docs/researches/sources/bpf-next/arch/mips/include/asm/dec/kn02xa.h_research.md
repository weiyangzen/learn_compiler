# Research: sources/bpf-next/arch/mips/include/asm/dec/kn02xa.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dec/kn02xa.h`
- Purpose: common low-level definitions for `KN02-BA` and `KN02-CA` systems, especially memory/control ASIC addresses.
- Important symbols/config: physical addresses for MER/MSR and CPU control ASIC registers, common MER/MSR bitfields, EAR format, plus bus-error init/handler prototypes.
- Dependencies/integration/risk: depends on `ioasic_addrs.h` for slot layout. Integration is early boot/error handling. Risk is that several registers are only partly documented and must be combined with board-specific extensions.
