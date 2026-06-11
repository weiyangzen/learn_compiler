# Research: sources/bpf-next/include/linux/mfd/stm32-lptimer.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/stm32-lptimer.h`
Register offsets, bitfields, hardware capability fields, and shared parent data for STM32 low-power timers. Important symbols are the MP25-specific extended registers, encoder/capture-compare capability detection bits, and `struct stm32_lptimer` holding clk/regmap/capability metadata for child drivers. Risk is SoC-version variation: some bit definitions combine multiple variants, so drivers must gate behavior using `version`, `has_encoder`, and `num_cc_chans`.
