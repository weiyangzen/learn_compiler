# Research: sources/bpf-next/arch/powerpc/math-emu/fsqrt.c

Source group: `group-000834-e2c5d6ead56a`
Grouped report: `Docs/researches/groups/group-000834-e2c5d6ead56a_research.md`

## `sources/bpf-next/arch/powerpc/math-emu/fsqrt.c`
Double square-root with explicit invalid exceptions for negative nonzero inputs (`VXSQRT`) and NaNs (`VXSNAN`), then `FP_SQRT_D` and pack. Dependency is `soft-fp` sqrt support. Study note: negative zero is intentionally allowed through because the guard excludes `FP_CLS_ZERO`.
