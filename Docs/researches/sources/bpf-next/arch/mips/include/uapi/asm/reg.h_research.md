# Research: sources/bpf-next/arch/mips/include/uapi/asm/reg.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/reg.h`
- Register-offset definitions for debuggers/core readers across MIPS32 and MIPS64 exception-frame layouts, with ABI aliases `EF_*`.
- Important symbols: `MIPS32_EF_*`, `MIPS64_EF_*`, `EF_SIZE`, and `_MIPS_SIM`-selected aliases.
- Study note: binary-tooling critical; offsets must match actual saved-frame layout used by the kernel.
