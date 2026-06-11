# Research: sources/binutils-gdb/bfd/pei-loongarch64.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pei-loongarch64.c`
- Purpose: LoongArch64 PE IMAGE COFF backend wrapper.
- Important symbols/configuration: target identity for LoongArch64, `TARGET_PAGESIZE 0x4000`, `COFF_WITH_peLoongArch64`, `COFF_LONG_SECTION_NAMES 0`, section-alignment table, and explicit PE32+ forcing via `AOUTSZ` / `PEAOUTHDR`.
- Dependencies: includes LoongArch64 COFF/PE headers plus `coff-loongarch64.c`.
- Integration role: modern 64-bit PE target built on the same generic `peXXigen.c` infrastructure as AArch64/RISC-V64.
- Risks: hard-coded page size and section-name heuristics may need synchronization with Windows/LoongArch PE conventions as the target evolves.
- Study notes: structure is nearly identical to `pei-aarch64.c` and `pei-riscv64.c`; differences are target arch IDs, page size, and included machine header.
