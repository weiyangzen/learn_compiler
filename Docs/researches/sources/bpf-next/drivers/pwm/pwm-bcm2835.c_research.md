# Research: sources/bpf-next/drivers/pwm/pwm-bcm2835.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-bcm2835.c`
- Purpose: two-channel BCM2835 PWM driver for Raspberry Pi-class hardware.
- Important symbols: `bcm2835_pwm_apply()` computes 32-bit `period_cycles`/`duty_cycles`, enforces minimum period count `2`, updates shared control bits for mode/polarity/enable; probe grabs an exclusive clock rate.
- Dependencies/integration: MMIO, enabled clock, OF match `brcm,bcm2835-pwm`, atomic-safe chip flag, PM ops only gate the clock.
- Risks: no `.get_state`, so core state is request-cache based; period overflow/underflow is explicitly guarded but full precision depends on rounded cycle counts; suspend/resume does not restore registers, only the clock.
- Study notes: the max-period derivation comment explains the exact overflow boundary for the 32-bit counter.
