# Research: sources/binutils-gdb/include/cgen/bitset.h

Source group: `group-000478-0e698fdf6f40`
Grouped report: `Docs/researches/groups/group-000478-0e698fdf6f40_research.md`

## `sources/binutils-gdb/include/cgen/bitset.h`
- Purpose and integration: declaration-only API for CGEN bitsets, represented as a byte string plus length. Used where generated opcode descriptions need compact set membership or union/intersection checks.
- Important symbols and risks: `CGEN_BITSET` stores `length` and `bits`; API covers creation, init, clear, add/set, compare, union, intersection, contains, and copy. Ownership/allocation rules are not described here, so callers must learn them from implementation.
