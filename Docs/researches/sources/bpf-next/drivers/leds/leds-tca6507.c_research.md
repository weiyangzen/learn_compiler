# Research: sources/bpf-next/drivers/leds/leds-tca6507.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-tca6507.c`
Purpose: complex I2C LED/GPIO driver for TI TCA6507, supporting 7 outputs that can be LEDs with shared hardware blink resources or plain output GPIOs.

Important symbols/configuration: `tca6507_chip` tracks a shadow register file, dirty-bit mask, three shared banks, per-LED bank assignments, and an async work item that flushes modified registers. `choose_times()` maps requested millisecond delays to the chip’s sparse time code table; `led_prepare()`/`led_assign()` are the core resource allocator that selects brightness banks and blink engines.

Dependencies/integration: DT child nodes provide `label`, optional default trigger, `reg`, and may be marked compatible `"gpio"` to become gpiolib lines. LED register writes are batched through `tca6507_work()` using SMBus byte writes.

Risks/study notes: write errors in the async worker are ignored. DT parsing writes `tca_leds[reg] = led` without a visible duplicate check, so repeated `reg` values silently overwrite earlier definitions.
