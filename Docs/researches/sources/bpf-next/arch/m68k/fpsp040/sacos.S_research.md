# Research: sources/bpf-next/arch/m68k/fpsp040/sacos.S

Source group: `group-000755-c3af2beb39ce`
Grouped report: `Docs/researches/groups/group-000755-c3af2beb39ce_research.md`

## `sources/bpf-next/arch/m68k/fpsp040/sacos.S`
- Purpose: software implementation of `facos`, with a separate denormal entry.
- Important symbols: `sacos`, `sacosd`, constants `PI`, `PIBY2`, branch labels `ACOSBIG`, `ACOSP1`.
- Dependencies: external `satan`, `t_operr`, `t_frcinx`; assumes user FPCR is saved in `d1` and may temporarily overwrite input memory at `a0`.
- Integration role: one transcendental kernel dispatched from `do_func`; it computes normal-range results via `2*atan(sqrt((1-x)/(1+x)))` and delegates exception/inexact reporting to shared helpers.
- Risks: clobbers the caller-provided operand slot to pass reduced arguments to `satan`; exact `|x|=1` cases intentionally trigger/avoid inexact in different ways, so FPCR restoration order matters.
- Study notes: denormal input is approximated as `pi/2` plus forced inexact, matching the documented small-argument behavior.
