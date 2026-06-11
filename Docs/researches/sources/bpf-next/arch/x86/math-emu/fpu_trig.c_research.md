# Research: sources/bpf-next/arch/x86/math-emu/fpu_trig.c

Source group: `group-000947-f72227e40573`
Grouped report: `Docs/researches/groups/group-000947-f72227e40573_research.md`

## `sources/bpf-next/arch/x86/math-emu/fpu_trig.c`
- Purpose: Implements x87 transcendental and remainder-style instructions plus argument reduction.
- Important symbols: `trig_arg()`, `f2xm1`, `fptan`, `fxtract`, `fsqrt_`, `frndint_`, `fsin`, `fcos`, `fsincos`, `do_fprem`, `fyl2x`, `fpatan`, `fprem`, `fprem1`, `fyl2xp1`, `fscale`, and dispatchers `FPU_triga/FPU_trigb`.
- Dependencies/integration: Built atop fixed-point polynomial helpers, `FPU_u_*` arithmetic kernels, rounding/control-word changes, and constant registers like `CONST_PI2`.
- Risks/study notes: This is the densest numerical logic in the subset. Many paths temporarily rewrite `control_word`, rely on high-precision fixed-point helpers, and encode 80486-specific quirks under `PECULIAR_486`.
