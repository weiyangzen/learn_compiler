# Research: sources/bpf-next/drivers/leds/leds-pca9532.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-pca9532.c`
- Purpose: driver for NXP PCA9530/31/32/33 LED dimmers, including optional GPIO and beeper support.
- Important symbols/config: chip-size-dependent register macros, `struct pca9532_data`, per-chip `pca9532_chip_info_tbl`, PWM/PSC shared resources, optional `CONFIG_LEDS_PCA9532_GPIO`.
- Core behavior: LEDs can be OFF/ON/PWM0/PWM1; `pca9532_calcpwm()` averages requested brightness for all LEDs sharing PWM0, `pca9532_set_blink()` programs shared PWM1 for hardware blink, and `PCA9532_TYPE_N2100_BEEP` repurposes PWM1 for an input-beeper device.
- Integration role: I2C driver with either platform data or DT-populated pdata (`nxp,pwm`, `nxp,psc`, child labels/types/default-state). Can also expose chip pins as GPIOs.
- Dependencies: SMBus byte ops, LED core, input subsystem, workqueue, optional gpiolib.
- Risks/study notes: PWM resources are globally shared and compromise per-LED independence; if beeper is enabled, hardware blink is disabled for LEDs; many SMBus writes ignore error handling.
