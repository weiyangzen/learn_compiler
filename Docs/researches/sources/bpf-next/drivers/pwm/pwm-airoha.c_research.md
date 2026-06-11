# Research: sources/bpf-next/drivers/pwm/pwm-airoha.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-airoha.c`
- Purpose: PWM driver for Airoha EN7581 hardware where 33 logical channels share only 8 waveform generators (“buckets”).
- Important symbols: bucket allocator/state in `struct airoha_pwm_bucket` and `airoha_pwm_get_generator()`; register helpers for GPIO vs SIPO flash maps; fixed tick model (`4 ms` period granularity, `255` duty granularity); SIPO refresh path in `airoha_pwm_sipo_init()`.
- Dependencies/integration: regmap from parent syscon, OF-only binding `airoha,en7581-pwm`, and standard `.apply`/`.get_state`; uses core serialization to mutate shared bucket accounting safely.
- Risks: channel configuration is globally coupled because reusing/recycling buckets affects shared hardware state; only normal polarity; period clamped to 4 ms..1 s with coarse rounding; SIPO channels require extra side-effectful refresh sequencing.
- Study notes: the interesting part is not per-channel PWM math but shared-generator allocation and the distinction between normal GPIO channels and SIPO-backed channels.
