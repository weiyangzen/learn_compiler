# Research: sources/elfutils/backends/sparc_regs.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/sparc_regs.c`
- Purpose: Maps SPARC DWARF register numbers to names, sets, bit widths, and DWARF types.
- Key symbols: `sparc_register_info` computes register count from ELF class, emits integer names `%g*`, `%o*`, `%l*`, `%i*`, floating `%f*`, and control-register names from a small table that differs for v8 vs v9. It marks stack/frame/IP-like registers as `DW_ATE_address`.
- Dependencies/integration/risks: Depends on `Ebl->class` and DWARF attribute constants. Used by pretty-printers, debuggers, and unwind diagnostics. Risk is encoded register-name policy in compact arithmetic, especially the 64-bit floating register remap (`regno = 32 + 2 * (regno - 32)`), which is easy to misread.
