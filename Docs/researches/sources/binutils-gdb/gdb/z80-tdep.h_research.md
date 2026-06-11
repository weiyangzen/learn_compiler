# Research: sources/binutils-gdb/gdb/z80-tdep.h

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/z80-tdep.h`
- Purpose: declares Z80 register numbering and packed-register sizes used by stubs and the tdep backend.
- Important symbols: `enum z80_regnum`, `Z80_NUM_REGS`, `Z80_REG_BYTES`, `EZ80_NUM_REGS`, `EZ80_REG_BYTES`.
- Dependencies: consumed by `z80-tdep.c` and any Z80 stub/tdesc code expecting this register order.
- Integration role: stable numbering contract across the Z80 port.
- Risks: assumes fixed register ordering and pair widths; eZ80 extension is appended, so mismatched target descriptions would break register mapping.
