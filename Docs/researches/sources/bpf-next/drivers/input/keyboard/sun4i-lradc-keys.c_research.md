# Research: sources/bpf-next/drivers/input/keyboard/sun4i-lradc-keys.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/sun4i-lradc-keys.c`
Allwinner LRADC-based analog key driver for resistor-ladder tablet buttons on channel 0. DT child nodes define `(channel, voltage, linux,code)` tuples, the IRQ converts raw 6-bit LRADC data into a voltage using a variant-specific Vref divisor, picks the closest configured voltage, caches the active keycode, and reports release on key-up IRQ. Integration is via OF compatibles for A10/A83T/R329, optional clock/reset handling, regulator-backed Vref, and optional wake IRQ; the important operational risk is that mapping is nearest-value, so resistor tolerances and supply variation directly affect key decoding.
