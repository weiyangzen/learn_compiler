# Research: sources/binutils-gdb/bfd/pei-aarch64.c

Source group: `group-000145-d5385b875897`
Grouped report: `Docs/researches/groups/group-000145-d5385b875897_research.md`

## `sources/binutils-gdb/bfd/pei-aarch64.c`
- Purpose: AArch64 PE/PEI backend wrapper that configures the generic COFF/PE implementation for little-endian AArch64 Windows-style images.
- Important symbols/configuration: target identity macros (`TARGET_SYM`, `TARGET_NAME`, `TARGET_ARCHITECTURE`, `TARGET_PAGESIZE`), `COFF_WITH_peAArch64`, `COFF_LONG_SECTION_NAMES 0`, PE section-alignment rules, and forced PE32+ layout via `AOUTSZ = PEPAOUTSZ`.
- Dependencies: includes AArch64 COFF headers, PE headers, `libpei.h`, and finally `coff-aarch64.c`, which consumes the macro configuration.
- Integration role: this file is mostly compile-time plumbing that specializes the shared PE code for AArch64.
- Risks: behavior is dominated by macro include-order and the downstream `coff-aarch64.c` template. Section-alignment policy is hard-coded and only covers a small set of standard section name patterns.
- Study notes: compare with `pei-loongarch64.c` and `pei-riscv64.c`; they follow the same pattern with target-specific macros and PE32+ enforcement.
