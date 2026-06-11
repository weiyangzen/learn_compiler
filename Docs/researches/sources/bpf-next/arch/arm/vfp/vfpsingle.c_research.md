# Research: sources/bpf-next/arch/arm/vfp/vfpsingle.c

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vfp/vfpsingle.c`
- Software emulation for single-precision VFP operations, mirroring the double-precision file: normalize/round, sqrt/div/add/mul/macc, comparisons, conversions, and vector iteration in `vfp_single_cpdo()`.
- Key helpers are `vfp_single_normaliseround`, `vfp_single_add`, `vfp_single_multiply`, `vfp_estimate_sqrt_significand`, and the `fops`/`fops_ext` tables. Integration mirrors the double path; risks are denormal handling, saturation/rounding edge cases, and keeping single/double semantics aligned where the architecture expects consistency.
