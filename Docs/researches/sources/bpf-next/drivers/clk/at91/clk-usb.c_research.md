# Research: sources/bpf-next/drivers/clk/at91/clk-usb.c

Source group: `group-001092-b211f196d830`
Grouped report: `Docs/researches/groups/group-001092-b211f196d830_research.md`

## `sources/bpf-next/drivers/clk/at91/clk-usb.c`
Purpose: USB clock support for three hardware styles: SAM9X5 multi-parent divider, SAM9N12 single-parent gated USB clock, and RM9200 PLLB-divisor USB clock. Important symbols are the two clock structs, the divider constants/masks, `at91sam9x5_clk_usb_*`, `at91sam9n12_clk_usb_*`, `at91rm9200_clk_usb_*`, and the four exported registration helpers. Dependencies are `regmap`, common clock rate/parent APIs, and SoC-provided parent lists or divisor tables. Integration role is to provide the `usbck` node consumed by system clocks such as `uhpck`/`udpck`. Risks/study notes: each flavor has materially different semantics, so SoC setup must pick the matching constructor; the rate search is simple and bounded, but only the sam9x5-style implementation carries context save/restore.
