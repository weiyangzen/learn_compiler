# Research: sources/bpf-next/arch/mips/include/asm/switch_to.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/asm/switch_to.h`
- Scheduler context-switch wrapper: coordinates `resume(prev,next,next_ti)` with FPU affinity cleanup, DSP/COP2 save-restore, LL/SC state clearing, userlocal register updates, and watch register restore.
- Important symbols/macros: `switch_to`, `__mips_mt_fpaff_switch_to`, `__clear_r5_hw_ll_bit`, `__clear_software_ll_bit`, `__sanitize_fcr31`; depends on FPU/DSP/COP2/watch helpers, `KSTK_STATUS`, `task_thread_info`, and many CPU feature flags.
- Risks/study notes: new threads skip all code after `resume()`, so pre-resume ordering matters; LLBit and FP exception sanitization are subtle architectural correctness requirements, not optional optimizations.
