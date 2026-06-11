# Research: sources/bpf-next/drivers/pwm/pwm-brcmstb.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-brcmstb.c`
- Purpose: Broadcom BCM7038/STB two-channel PWM driver that derives output from a variable-frequency stage feeding a constant-frequency stage.
- Important symbols: `brcmstb_pwm_config()` searches a power-of-two-like `cword` to derive a usable base rate and then programs `PWM_PERIOD`/`PWM_ON`; `brcmstb_pwm_enable_set()` toggles output-enable, start, and open-drain bits.
- Dependencies/integration: MMIO, clock, OF match `brcm,bcm7038-pwm`, PM ops only gate the clock, `.apply` supports normal polarity only.
- Risks: period/duty range depends on the two-stage clocking model and 8-bit on/period registers; 100% duty is handled specially; no readback path.
- Study notes: understanding the `cword` math is essential because the hardware is not a direct counter-based PWM.
