# Research: sources/bpf-next/arch/m68k/fpsp040/round.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/round.S`
- Purpose: rounding, normalization, and denormalization core used across the FPSP.
- Important symbols: `round`, `ext_grs`, per-mode handlers `rnd_near/rnd_zero/rnd_mnus/rnd_plus`, per-precision incrementors `add_ext/add_sgl/add_dbl`, plus normalization helpers `nrm_zero`, `nrm_set`, `denorm`, `dnrm_lp`.
- Dependencies: uses `fpsp.h` scratch layout and updates `USER_FPSR` inexact bits directly; called by many modules (`smovecr`, `sint`, `res_func`, `kernel_ex`, `setox` paths).
- Integration role: numerical primitive layer for precision control. Everything that needs IEEE-style round-to-nearest/zero/plus/minus for ext/sgl/dbl funnels through here.
- Risks: `d0` and `d1` carry overloaded calling conventions (`g/r/s`, precision, mode); `dnrm_lp` treats E3/WBTEMP cases specially; off-by-one errors here would corrupt virtually every emulated result.
- Study notes: `ext_grs` explains how the package derives guard/round/sticky from extended results before truncation. `nrm_zero` vs `nrm_set` is the main “denorm-aware vs force-normalize” distinction.
