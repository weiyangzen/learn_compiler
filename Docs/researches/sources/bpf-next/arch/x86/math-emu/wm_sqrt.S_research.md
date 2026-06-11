# Research: sources/bpf-next/arch/x86/math-emu/wm_sqrt.S

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/math-emu/wm_sqrt.S`
Purpose: fixed-point square root for normalized positive values in `[1.0, 4.0)`, using a rough linear estimate plus Newton iterations. Important symbols: `wm_sqrt`, local argument/accumulator storage, multiple refinement stages, and final jump into `fpu_reg_round`. Dependencies/integration: higher-level sqrt code must validate sign/tag and exponent range; this file only computes significand/exponent and relies on the shared rounding engine. Risks: algorithmic boundary cases are handled with hand-tuned thresholds around near-exact rounding, so this is precision-sensitive legacy assembly rather than a generic sqrt implementation.
