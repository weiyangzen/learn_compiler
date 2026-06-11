# Research: sources/binutils-gdb/bfd/cpu-z80.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-z80.c`
- Purpose: declares multiple Z80-family machines and a custom compatibility lattice across Z80/Z180/eZ80/R800/Z80N variants.
- Important symbols/deps: `compatible()` implements asymmetric promotion rules; `arch_info_struct[]` lists variants including 24-bit-address `ez80-adl`; exports `bfd_z80_arch`.
- Integration/risk/study: compatibility semantics are richer than exact-machine matching and encode family relationships directly in BFD; `gbz80` is intentionally isolated, so new variants must be placed carefully to avoid accidental cross-compatibility.
