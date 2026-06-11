# Research: sources/elfutils/backends/sparc_cfi.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/sparc_cfi.c`
- Purpose: Supplies ABI-default DWARF CFI state for SPARC unwinding.
- Key symbols: `sparc_abi_cfi` sets a static `abi_cfi` byte program containing `DW_CFA_same_value` for integer, floating-point, condition-code, soft frame-pointer, and `%gsr` registers; `data_alignment_factor = 4`; `return_address_register = 31` (`%i7`).
- Dependencies/integration/risks: Depends on DWARF opcodes and ULEB128 macros from backend headers. It seeds unwinding when no explicit CFI is present. Study note: one entry comments `%f0 .. %f32` but includes a suspicious repeated `SV (52)` near the end of that run, worth checking against SPARC DWARF register numbering.
