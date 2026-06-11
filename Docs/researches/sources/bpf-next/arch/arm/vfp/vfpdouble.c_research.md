# Research: sources/bpf-next/arch/arm/vfp/vfpdouble.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vfp/vfpdouble.c`
- Software emulation for double-precision VFP operations: normalize/round, NaN propagation, comparisons, conversions, sqrt/div/add/mul/macc families, and vector iteration in `vfp_double_cpdo()`.
- Important structures are `fops[]`, `fops_ext[]`, and helpers like `vfp_double_normaliseround`, `vfp_double_add`, `vfp_double_multiply`, `vfp_propagate_nan`. Integration depends on `vfpinstr.h`, register accessors in `vfphw.S`, and FPSCR semantics; main risks are IEEE-754 edge cases, exception flag propagation, and vector-lane stepping logic.
