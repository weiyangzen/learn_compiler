# Research: sources/bpf-next/drivers/pwm/pwm-pca9685.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-pca9685.c`
- Purpose: PCA9685 16-channel 12-bit PWM driver using the waveform API, plus one extra synthetic “ALL_LED” channel.
- Important symbols/config: chip-wide `PRESCALE` sets output frequency, so `pca9685_prescaler_can_change()` guards period changes; `struct pca9685_waveform` stores 4 LED on/off bytes and the chosen prescale; runtime PM maps to MODE1 sleep state.
- Dependencies/integration: I2C + `regmap`, OF/ACPI support, optional properties `invert` and `open-drain`; register cache is configured carefully because `ALL_LED` writes affect all per-channel registers.
- Risks/study notes: only the currently sole enabled channel may change prescale; request/free track enabled channels in a bitmap rather than hardware alone; waveform API exposes duty offset, which matches this chip unusually well.
