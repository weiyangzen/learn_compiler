# Research: sources/bpf-next/drivers/leds/leds-adp5520.c

Source group: `group-002064-a03fe3eb98d5`
Grouped report: `Docs/researches/groups/group-002064-a03fe3eb98d5_research.md`

## `sources/bpf-next/drivers/leds/leds-adp5520.c`
- Purpose: Legacy platform-data driver for ADP5520/ADP5501 PMIC LED outputs.
- Important symbols/config: `struct adp5520_led`, current programming via `adp5520_led_set()` (`value >> 2`), per-LED enable/setup in `adp5520_led_setup()`, and global timing/fade initialization in `adp5520_led_prepare()`.
- Integration/risks/study notes: depends on ADP5520 MFD register helpers and classic `struct led_info` platform data. There is no DT path here; behavior is entirely shaped by platform data flags and LED ordering.
