# Research: sources/elfutils/backends/m68k_cfi.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/m68k_cfi.c`
Purpose: default DWARF CFI for m68k. Important symbols: `m68k_abi_cfi`, saved-register list for `%d2-%d7` and `%a2-%a6`, CFA based on SP, `return_address_register = 24`. Integration role: provides minimal ABI unwind defaults when no explicit CFI says otherwise; risk is intentionally limited scope, with no modeling for FPU preservation.
