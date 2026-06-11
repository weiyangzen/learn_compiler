# Research: sources/bpf-next/arch/arm/nwfpe/fpmodule.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/nwfpe/fpmodule.c`
Purpose: module/runtime integration for NWFPE into the ARM undefined-instruction path and thread lifecycle. Important symbols: `fpe_init`, `fpe_exit`, `nwfpe_notify`, `float_raise`, `orig_fp_enter`, and patched `kern_fp_enter`/`fp_enter`. Dependencies/integration: hooks thread flush notification, installs `nwfpe_enter` as the FP handler, validates `FPA11`/`FPREG` sizes, and raises `SIGFPE` based on FPSR trap bits. Risks/study notes: handler patching is global and invasive; module vs built-in paths differ (`send_sig` aliasing, `fpe_type` selection).
