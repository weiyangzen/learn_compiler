# Research: sources/binutils-gdb/gdb/nds32-tdep.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/nds32-tdep.h`
Purpose: NDS32 arch-specific constants and per-gdbarch private state. Important symbols: `enum nds32_regnum` fixes core register numbering and `NDS32_FD0_REGNUM`; `nds32_gdbarch_tdep` stores guessed FPU config, pseudo-FSR mode, cached `fs0` regnum, and ELF ABI. Integration: shared by NDS32 tdep code and any architecture-specific helpers. Risk/study note: the tdep fields are runtime-derived, so callers should not assume a fixed FPU layout.
