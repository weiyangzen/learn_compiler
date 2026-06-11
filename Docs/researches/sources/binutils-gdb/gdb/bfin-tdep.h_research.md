# Research: sources/binutils-gdb/gdb/bfin-tdep.h

Source group: `group-000284-0cb52af7d5b9`
Grouped report: `Docs/researches/groups/group-000284-0cb52af7d5b9_research.md`

## `sources/binutils-gdb/gdb/bfin-tdep.h`
- Purpose: declares Blackfin register numbering, ABI enum, and architecture-specific tdep payload.
- Important symbols: `enum gdb_regnum`, `BFIN_NUM_REGS`, `BFIN_NUM_PSEUDO_REGS`, `enum bfin_abi`, `struct bfin_gdbarch_tdep`, and `bfin_abi`.
- Dependencies: `gdbarch.h`.
- Integration role: shared constant/source-of-truth header used by generic Blackfin code and Linux-specific extensions.
- Risks: register numbering is ABI-critical and must stay aligned with remote stubs, DWARF maps, and sigcontext tables.
- Study notes: note that `BFIN_PC_REGNUM` is a remotely managed pseudo-register while `BFIN_CC_REGNUM` is synthesized locally from `ASTAT`.
