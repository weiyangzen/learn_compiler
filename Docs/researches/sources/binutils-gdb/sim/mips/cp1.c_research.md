# Research: sources/binutils-gdb/sim/mips/cp1.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/cp1.c`
- Purpose: implements MIPS CP1 floating-point register access, FCSR/FCR handling, IEEE754 operation wrappers, conversions, paired-single/MIPS-3D helpers, and exception-status propagation.
- Important symbols/configuration: `value_fpr`/`store_fpr`, `value_fcr`/`store_fcr`, `update_fcsr`, `rounding_mode`, `denorm_mode`, arithmetic wrappers (`fp_add/sub/mul/div/...`), MAC/FMAC helpers, reciprocal/rsqrt helpers, comparisons, classification, and conversions.
- Dependencies/integration: depends on `sim-main.h`, CP1/FCSR macros from `cp1.h`, simulator FPU primitives (`sim_fpu_*`), and broader CPU state macros such as `FGR`, `FCSR`, `FPR_STATE`, `SignalException*`, `SizeFGR()`.
- Risks/study notes: register-format tracking is strict and can degrade state to `fmt_unknown` on mismatched access; 32-bit FGR mode rejects odd-register double/long access; many helpers update FCSR before/after result publication, so exception timing matters; this file is central for ISA-visible FP corner cases.
