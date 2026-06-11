# Research: sources/elfutils/backends/x86_64_retval.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_64_retval.c`
- Purpose: Implements Linux x86-64 ABI return-value location inference from DWARF types.
- Key symbols: `loc_intreg` uses `%rax/%rdx`; `loc_x87reg` uses `%st(0)/%st(1)`; `loc_ssereg` uses `%xmm0/%xmm1`; `loc_aggregate` models hidden sret pointer in `%rax`. `x86_64_return_value_location` distinguishes integer/pointer, float, complex float, and small aggregate returns by size and encoding.
- Dependencies/integration/risks: Depends on libdw type inspection and backend DWARF register numbering. Integration role is high-level “where is the function result?” queries. The file explicitly documents a known limitation: small aggregates are assumed integer-like unless field-by-field ABI classification is implemented.
