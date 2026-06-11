# Research: sources/elfutils/backends/ia64_retval.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/ia64_retval.c`
Purpose: implements IA-64 ABI return-value placement, including homogeneous floating-point aggregates. Important symbols: multi-register `loc_intreg`, generated `loc_fpreg_*`, `loc_aggregate`, `compute_hfa`, `hfa_type`, `ia64_return_value_location`; dependencies are deep DWARF type traversal helpers. Integration role: one of the richer ABI hooks here, deciding between integer registers, FP registers, HFA packing, or hidden-address return; risk is recursive HFA logic complexity, especially unions/arrays and mixed encodings, where unsupported cases surface as `9`/`-2`.
