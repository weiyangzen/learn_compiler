# Research: sources/bpf-next/drivers/pwm/pwm-bcm-kona.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-bcm-kona.c`
- Purpose: Broadcom Kona PWM driver for six channels with unusual “trigger/smooth” update semantics and no true disable bit.
- Important symbols: `kona_pwmc_prepare_for_settings()`/`apply_settings()` implement the hardware’s required trigger handshake; `kona_pwmc_disable()` emulates disable by programming zero duty/period; `kona_pwmc_set_polarity()` needs the clock enabled even when PWM is off.
- Dependencies/integration: MMIO, raw clock enable/disable, OF match `brcm,kona-pwm`, core `.apply`.
- Risks: comments describe several hardware quirks, especially constant-high behavior if trigger/smooth are mishandled and output state dependence on clock gating; enabling before configuring preserves legacy behavior but may glitch.
- Study notes: this backend is mostly about sequencing register writes safely around the trigger bit.
