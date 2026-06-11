# Research: sources/bpftrace/src/stdlib/include/asm/riscv/swab.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/asm/riscv/swab.h`
Purpose: generic RISC-V swab capability declaration keyed off word size. Important symbols: includes `asm/bitsperlong.h`; defines `__SWAB_64_THRU_32__` on 32-bit builds when GNU extensions or kernel mode allow 64-bit types. Integration role: configures generic byte-swap helpers without providing arch-specific asm. Risks/study notes: precedence in `defined(__GNUC__) && !defined(__STRICT_ANSI__) || defined(__KERNEL__)` matters; practical meaning is “GNU non-strict userspace or kernel.”
