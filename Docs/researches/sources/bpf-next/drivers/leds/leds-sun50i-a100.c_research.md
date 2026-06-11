# Research: sources/bpf-next/drivers/leds/leds-sun50i-a100.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-sun50i-a100.c`
Purpose: multicolor LED controller for Allwinner A100, driving up to 1024 RGB LEDs through a memory buffer transferred by DMA or PIO.

Important symbols/configuration: `sun50i_a100_ledc` owns MMIO base, clocks/reset, transfer buffer, optional DMA channel, transfer queue state, pixel format, timing values, and flexible-array LED descriptors. `sun50i_a100_ledc_brightness_set()` computes RGB channel components, writes one packed 24-bit word into `buffer[addr]`, and either starts or queues a hardware transfer. Timing and pixel order come from device properties such as `allwinner,pixel-format`, `allwinner,t0h-ns`, etc.

Dependencies/integration: platform resources, IRQ, optional DMA slave channel `"tx"`, LED multicolor class, and child fwnodes with `reg` and `color = LED_COLOR_ID_RGB`. PM suspend/resume reasserts reset and reapplies format/timing.

Risks/study notes: child-node validation checks address range and color but does not visibly reject duplicate `reg` values, so two DT nodes can target the same buffer slot. Suspend busy-waits for transfers to finish with no hard timeout.
