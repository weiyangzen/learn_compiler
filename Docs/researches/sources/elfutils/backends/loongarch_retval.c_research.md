# Research: sources/elfutils/backends/loongarch_retval.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/loongarch_retval.c`
Purpose: computes LoongArch return-value locations for scalars, composites, floats, and complex floats. Important symbols: `dwarf_bytesize_aux`, `pass_in_gpr`, `pass_by_ref`, `pass_in_fpr`, `loongarch_return_value_location`; dependencies are DWARF size/encoding queries. Integration role: models the LP64-style ABI rule that values up to 16 bytes return in `a0/a1` or `fa0/fa1`, larger aggregates by hidden reference; risk is simplified aggregate handling with no flattening logic beyond size-based classification.
