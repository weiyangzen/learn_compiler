# Research: sources/bpf-next/drivers/rtc/rtc-pcf8563.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcf8563.c`
- Purpose: I2C RTC driver for `PCF8563` and compatible variants, with time/alarm, low-voltage reporting, optional clock-output provider, and wake-capable alarm IRQs.
- Important symbols/config: `PCF8563_MO_C` is the century bit with ambiguous semantics; `struct pcf8563` stores `c_polarity` to interpret it heuristically; `pcf8563_clkout_ops` implements the common-clock output.
- Dependencies: `regmap`, RTC core, common clock framework, I2C, OF compatibles.
- Integration role: `pcf8563_probe()` sets timer to lowest frequency for power saving, clears status/interrupts, registers the RTC, and optionally exposes the square-wave output as a clock provider.
- Risks: century handling is heuristic and only reliable within the assumed `1970..2069` window; `set_time()` depends on `c_polarity`, which is learned from prior reads, so century-bit behavior is variant- and history-sensitive.
- Study notes: unlike newer chips, alarm accuracy is minute-only. The clkout registration path disables output first, then re-exposes it through CCF with selectable `32768/1024/32/1 Hz`.
