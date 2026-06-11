# Research: sources/elfutils/backends/sh_retval.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/sh_retval.c`
- Purpose: Implements SH/Linux ABI return-value location decoding from DWARF type info via `sh_return_value_location`.
- Key symbols: `loc_intreg` maps integer returns to `r0`/`r1`; `loc_fpreg` maps float returns to `fr0`/`fr1`; `SVR4_STRUCT_RETURN` is explicitly disabled. The function peels the return type with `dwarf_peeled_die_type`, handles base/enums/pointers/subranges, and uses `DW_AT_byte_size` plus `DW_AT_encoding` to choose integer vs float register locations.
- Dependencies/integration/risks: Depends on libdw helpers and backend macros from `libebl_CPU.h`. Integration role is backend support for `dwfl_module_return_value_location`-style queries. Risk is intentionally incomplete ABI modeling: aggregates and unfamiliar well-formed types fall back to `-2`, and pointer size is hardcoded to 4 if DWARF size is missing.
