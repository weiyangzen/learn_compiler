# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/dw-regnums.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/dw-regnums.s`
Purpose: positive CFI/DWARF register-number lockfile for GPR, FPR, vector registers, and aliases like `fp`. Important symbols/config are `_start`, `.cfi_offset` mappings, and the numeric-vs-ABI-name duplication that checks both parser tables and stable regnums. Dependencies are GAS register-name parsing plus DWARF register maps; risk is ABI-breaking renumbering or alias regressions. Study note: vector registers are included even though comments note real unwind use is unlikely.
