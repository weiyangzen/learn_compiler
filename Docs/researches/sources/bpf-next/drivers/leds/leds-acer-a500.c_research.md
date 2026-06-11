# Research: sources/bpf-next/drivers/leds/leds-acer-a500.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-acer-a500.c`
- Purpose: Simple EC/regmap LED driver for Acer Iconia A500 power/charge button LEDs.
- Important symbols/config: reset sequence `a500_ec_leds_reset_seq`, per-color one-register enable sequences, and `struct a500_led` cross-link via `other` because hardware lacks independent off controls.
- Integration/risks/study notes: uses parent-provided `KB930` regmap and registers two boolean LEDs with suspend/resume. Turning one LED off resets both and optionally restores the other based on cached software brightness, so hardware state can diverge if something else manipulates the EC.
