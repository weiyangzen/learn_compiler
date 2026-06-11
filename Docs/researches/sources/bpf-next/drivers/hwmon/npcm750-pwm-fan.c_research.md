# Research: sources/bpf-next/drivers/hwmon/npcm750-pwm-fan.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/npcm750-pwm-fan.c`
- Purpose: platform `hwmon` driver for Nuvoton NPCM7xx/NPCM8xx PWM outputs and fan tach capture hardware, plus optional thermal cooling devices derived from DT `cooling-levels`.
- Important symbols: `struct npcm7xx_pwm_fan_data` owns MMIO bases, clocks, IRQs, per-fan sampling state, timer, and cooling devices; `npcm7xx_pwm_config_set()` drives comparator/enable/invert bits; tach path centers on `npcm7xx_fan_start_capture()`, ISR `npcm7xx_fan_isr()`, and timer-based polling `npcm7xx_fan_polling()`.
- Configuration/dependencies: depends on platform resources `pwm` and `fan`, clocks `"pwm"`/`"fan"`, 8 fan IRQs, and child DT nodes carrying `reg`, `fan-tach-ch`, and optional `cooling-levels`. Match data selects 8 PWM channels for NPCM7xx or 12 for NPCM8xx.
- Integration role: initializes PWM frequency near 25 kHz, configures tach capture hardware, registers hwmon channels conditionally based on DT-enabled fan/PWM presence, and optionally hooks each PWM into the thermal framework as a cooling device.
- Risks: ISR maps module number by subtracting from `fan_irq[0]`, assuming contiguous IRQ numbering; one shared timer is initialized inside a loop at first present fan, so timer lifecycle is minimal and there is no visible remove/shutdown cleanup; tach measurement depends on sampling state machine and timeout heuristics, making low-speed or noisy fans sensitive.
- Study notes: combines three kernel subsystems in one file (`hwmon`, `thermal`, platform MMIO/IRQ). The fan logic is hardware-centric and worth tracing with the register macros first.
