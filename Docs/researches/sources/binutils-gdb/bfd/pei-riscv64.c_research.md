# Research: sources/binutils-gdb/bfd/pei-riscv64.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pei-riscv64.c`
- Purpose: RISC-V 64-bit PE IMAGE COFF backend wrapper.
- Important symbols/configuration: `TARGET_ARCHITECTURE bfd_arch_riscv`, `TARGET_PAGESIZE 0x4000`, `COFF_WITH_peRiscV64`, `COFF_LONG_SECTION_NAMES 0`, standard section-alignment table, PE32+ enforcement via `AOUTSZ`/`PEAOUTHDR`.
- Dependencies: includes `coff/riscv64.h`, PE/COFF support headers, and `coff-riscv64.c`.
- Integration role: plugs RISC-V64 into the generic PE machinery.
- Risks: same macro-template fragility as other new 64-bit PE targets; any RISC-V-specific unwind/debug sections would need support in the included backend or generic code.
- Study notes: this is a straight analogue of the AArch64/LoongArch64 wrappers.
