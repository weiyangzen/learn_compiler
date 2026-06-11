# Research: sources/elfutils/backends/sparc_retval.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/sparc_retval.c`
- Purpose: Determines SPARC return-value storage locations from DWARF function type info.
- Key symbols: `loc_intreg` maps returns to `%o0/%o1`; `loc_fpreg` covers `%f0..%f3`; `loc_aggregate` models structure-return via hidden pointer in `%o0` using `DW_OP_breg8`. `sparc_return_value_location` handles scalar types by size/encoding and small aggregates (`<= 8`) in integer regs, larger ones via hidden-address return.
- Dependencies/integration/risks: Depends on libdw type helpers like `dwarf_diecu` and `dwarf_aggregate_size`. Integration is backend return-value inspection. Risk is simplified ABI modeling: only small aggregates are special-cased, and mixed-field aggregate classification is not analyzed field-by-field.
