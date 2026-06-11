# Research: sources/bpf-next/drivers/leds/leds-apu.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-apu.c`
- Purpose: DMI-gated front-panel LED driver for PC Engines APU1, using direct MMIO writes to GPIO bytes.
- Important symbols/config: `apu1_led_profile[]` defines three LEDs, initial brightness defaults, and MMIO offsets; `apu1_led_brightness_set()` writes `APU1_LEDON`/`APU1_LEDOFF` under a spinlock.
- Integration/risks/study notes: this is a singleton-style platform driver with global `apu_led` state and no DT/MFD integration. It manually registers/unregisters LEDs and relies on DMI matching plus platform device self-creation.
