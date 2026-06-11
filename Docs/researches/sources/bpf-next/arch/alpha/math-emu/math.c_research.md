# Research: sources/bpf-next/arch/alpha/math-emu/math.c

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/alpha/math-emu/math.c`
Core Alpha floating-point instruction emulator. `alpha_fp_emul()` fetches the trapped instruction with `get_user`, decodes opcode fields (`fa/fb/fc/func/src/mode`), uses soft-fp macros for S/D/Q operations and conversions, writes results back to FP registers immediately, and updates FP exception state in both software (`ieee_state`) and hardware (`fpcr`); `alpha_fp_emul_imprecise()` walks backward through the trap shadow to identify the triggering instruction for imprecise exceptions. Dependencies are Alpha FP register access helpers, `soft-fp`, thread IEEE state, and optional module hook replacement. Risks are decode completeness, fault handling on `get_user`, and subtle exception/NaN semantics; study this together with `sfp-util.h` and Alpha FP register helpers.
