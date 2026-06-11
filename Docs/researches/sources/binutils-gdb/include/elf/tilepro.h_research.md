# Research: sources/binutils-gdb/include/elf/tilepro.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/tilepro.h`
- Purpose: TILEPro analogue of `tilegx.h`, with standard relocs, split immediates, GOT/PLT, TLS, and GNU vtable extensions.
- Important symbols: The relocation family distinguishes field position (`X0/X1/Y0/Y1`), value interpretation (`LO/HI/HA`), and addressing model (`PCREL`, `GOT`, `TLS_*`).
- Risks/study notes: As with TILE-Gx, relocation names encode instruction slotting details; treating them as mere arithmetic variants would be wrong. Undefined gaps imply long-term ABI preservation around reserved numbers.
