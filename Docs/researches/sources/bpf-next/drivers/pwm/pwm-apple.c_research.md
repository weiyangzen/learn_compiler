# Research: sources/bpf-next/drivers/pwm/pwm-apple.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-apple.c`
- Purpose: single-channel Apple SoC PWM driver using MMIO cycle counters and a fixed input clock.
- Important symbols: `APPLE_PWM_CTRL`, `APPLE_PWM_ON_CYCLES`, `APPLE_PWM_OFF_CYCLES`; `apple_pwm_apply()` converts ns to cycle counts and triggers updates by writing control bits; `apple_pwm_get_state()` reads back cycles and reconstructs timing.
- Dependencies/integration: platform MMIO resource plus enabled clock, OF match `apple,s5l-fpwm`, standard `.apply`/`.get_state`.
- Risks: only normal polarity despite hardware invert bit existing in register definitions; on/off counts saturate at `0xffffffff`; writes are shadowed until control write; no explicit handling for zero/100% edge cases beyond controller semantics in the file header.
- Study notes: the probe-side guard `clkrate <= NSEC_PER_SEC` exists solely to keep math safe in `.apply`.
