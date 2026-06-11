# Research: sources/binutils-gdb/config/bfd64.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bfd64.m4`
Purpose: detect whether the in-tree BFD being built exposes `BFD64`.

Important symbols/configuration: `BFD_64_BIT`; sets shell var `have_64_bit_bfd`. Dependencies: `bfd.h` from explicit in-tree include paths, preprocessor grep. Integration role: consumers can adapt to 64-bit BFD capability without reading BFD build config directly. Risks/study notes: intentionally not cached because the BFD target set may change across multi-target builds.
