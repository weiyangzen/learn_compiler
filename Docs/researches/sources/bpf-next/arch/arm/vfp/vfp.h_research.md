# Research: sources/bpf-next/arch/arm/vfp/vfp.h

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/vfp/vfp.h`
- Core internal header for ARM VFP emulation/state handling: bit-manipulation helpers, 128-bit arithmetic helpers, unpacked `vfp_single`/`vfp_double` representations, type classification macros, ABI register access prototypes, and operation table definitions.
- Dependencies include inline ARM asm, `do_div`, and FPSCR/FPEXC semantics from `asm/vfp.h`. This file is the conceptual backbone of `vfpsingle.c`/`vfpdouble.c`; risks are numeric corner cases, denormal/NaN handling, and the inline-asm helpers whose correctness is assumed everywhere else.
