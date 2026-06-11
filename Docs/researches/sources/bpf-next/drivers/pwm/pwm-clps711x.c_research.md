# Research: sources/bpf-next/drivers/pwm/pwm-clps711x.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-clps711x.c`
- Purpose: very small CLPS711X PWM driver exposing two channels backed by nibble-wide duty fields in a shared register.
- Important symbols: `.request` caches a fixed period from the input clock into `pwm->args.period`; `.apply` requires that exact period and programs a 4-bit duty value into `PMPCON`.
- Dependencies/integration: MMIO register pointer plus clock handle, OF match `cirrus,ep7209-pwm`, simple `.request`/`.apply`.
- Risks: period is not configurable; duty resolution is only 16 steps; only normal polarity; no explicit clock enabling in this driver, so it assumes the clock is readable without runtime management.
- Study notes: good example of a backend encoding hardware constraints through `pwm->args.period` rather than runtime rounding.
