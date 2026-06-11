# Research: sources/bpf-next/drivers/media/dvb-frontends/ves1x93.h

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/ves1x93.h`
- Purpose: public attach/config header for the `ves1x93` demod family.
- Important symbols: `struct ves1x93_config` with `demod_address`, `xin`, and `invert_pwm`; `ves1x93_attach(...)`.
- Dependencies: DVB frontend header types.
- Integration role: board drivers provide the crystal frequency and PWM polarity quirk during attach.
- Risks: disabled-build inline stub returns `NULL`; callers must distinguish absence from probe failure only by logs/context.
- Study notes: only one board quirk is exposed here, and it feeds both init and runtime AGC programming in the implementation.
