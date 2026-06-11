# Research: sources/elfutils/backends/riscv_cfi.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/riscv_cfi.c`
Purpose: default DWARF CFI for RISC-V. Important symbols: `riscv_abi_cfi`, CFA on `r2`, RA `r1`, callee-saved integer `s*` and FP `fs*`, `data_alignment_factor = -4`. Integration role: unwind baseline for RISC-V backends. Risk is that hardcoded alignment factor and saved-register list must track ABI/XLEN conventions.
