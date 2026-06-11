# Research: sources/bpf-next/drivers/leds/leds-bcm6358.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-bcm6358.c`
- Purpose: Memory-mapped serial LED driver for BCM6358 with simple per-bit on/off control.
- Important symbols/config: `BCM6358_REG_MODE`, `BCM6358_REG_CTRL`, busy polling through `bcm6358_led_busy()`, DT properties `brcm,clk-dat-low` and `brcm,clk-div`, and child `reg` pins up to 32.
- Integration/risks/study notes: platform driver with spinlock-protected register access and default-state restoration from hardware. There is no hardware blink support here; writes block on a polling loop with `udelay()`.
