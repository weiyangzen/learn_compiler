# Research: sources/bpf-next/drivers/leds/leds-bcm6328.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-bcm6328.c`
- Purpose: Memory-mapped LED controller driver for Broadcom BCM6328, supporting direct on/off LEDs, two shared hardware blink slots, and hardware-controlled link/activity LEDs.
- Important symbols/config: split mode registers `MODE_HI/LO`, shared blink timing fields in `REG_INIT`, `bcm6328_hwled()` for `brcm,hardware-controlled` children, and `bcm6328_blink_set()` slot-allocation logic.
- Integration/risks/study notes: DT-driven platform driver using child `reg` plus optional serial LED config properties. The main study point is resource contention: only two hardware blink intervals exist, so unsupported timings fall back to software blink by returning `-EINVAL`.
