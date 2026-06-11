# Research: sources/bpf-next/drivers/gpio/gpio-ath79.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-ath79.c`
- Purpose: Atheros AR71xx/AR724x/AR913x/AR9340 GPIO controller driver built on `gpio_generic_chip`, with optional interrupt-controller support.
- Important symbols/config: basic data path uses `IN`, `SET`, `CLEAR`, and optionally inverted OE programming for `qca,ar9340-gpio`; IRQ handling manipulates `INT_ENABLE`, `INT_MASK`, `INT_TYPE`, `INT_POLARITY`, and tracks `both_edges` in software so polarity can be flipped after each interrupt.
- Dependencies/integration/risk/study notes: OF properties drive `ngpios` and whether interrupt support is enabled; both-edge emulation depends on reading current input state in the chained handler, so timing around rapid toggles is the main behavior to understand when studying this controller.
