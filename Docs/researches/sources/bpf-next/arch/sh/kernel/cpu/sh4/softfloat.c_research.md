# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/softfloat.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/softfloat.c`
- Software floating-point primitives used by SH-4 denormal emulation: packing/unpacking IEEE formats, normalization, add/sub/mul/div for `float32/float64`, and conversion `float64_to_float32()`. It raises FPSCR-style exception flags via callbacks into `fpu.c`.
- Dependencies are minimal but semantic coupling to `float_rounding_mode()`/`float_raise()` is strong. Study note: this is not a full standalone libm replacement; it specifically supports the trap-recovery path for subnormal cases.
