# Research: sources/elfutils/backends/mips_cfi.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/mips_cfi.c`
Purpose: default ABI CFI for MIPS. Important symbols: `mips_abi_cfi`, CFA on register 31, callee-saved `s0-s7`, `gp`, `sp`, `fp`, plus `DW_CFA_val_offset` on `sp`; `return_address_register = 31`. Integration role: unwinder fallback metadata; risk is the unusual initial `DW_CFA_def_cfa` on register 31 as encoded here, so this file deserves comparison with the intended ABI rule if unwind behavior looks odd.
