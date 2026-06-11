# Research: sources/bpf-next/drivers/leds/leds-pca963x.c

Source group: `group-002066-f3d3e271288d`
Grouped report: `Docs/researches/groups/group-002066-f3d3e271288d_research.md`

## `sources/bpf-next/drivers/leds/leds-pca963x.c`
- Purpose: driver for PCA9632/33/34/35 LED controllers with optional hardware blinking.
- Important symbols/config: `pca963x_chipdef` with per-chip register bases and LED count, group PWM/frequency registers, `nxp,hw-blink`, `nxp,period-scale`, `nxp,totem-pole`, `nxp,inverted-out`.
- Core behavior: per-LED brightness uses dedicated PWM registers; hardware blink uses group PWM/frequency, so all blinking LEDs share one timing profile. Suspend/resume toggles `MODE1_SLEEP`.
- Integration role: I2C driver that requires child LED nodes and registers them with `devm_led_classdev_register_ext`.
- Dependencies: SMBus byte ops, device properties/OF, LED core with PM ops.
- Risks/study notes: blink semantics intentionally violate per-LED independence because hardware is global; probe powers the chip down initially and clears all LEDOUT registers before LED registration.
