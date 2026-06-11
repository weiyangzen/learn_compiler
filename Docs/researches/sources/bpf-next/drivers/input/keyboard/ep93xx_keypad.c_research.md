# Research: sources/bpf-next/drivers/input/keyboard/ep93xx_keypad.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/ep93xx_keypad.c`
- Purpose: platform driver for the EP93xx matrix keypad controller using MMIO registers and a single IRQ-driven capture register.
- Important symbols/config: register layout `KEY_INIT`, `KEY_DIAG`, `KEY_REG`; debounce/prescale fields; state in `struct ep93xx_keypad`; fixed 8x8 matrix keymap.
- Dependencies/integration: uses matrix-keypad helpers, platform clock/MMIO APIs, wake IRQ plumbing, and simple PM ops.
- Risks: event model is limited by hardware to `0/1/2 keys` states from `KEY_REG`; more complex rollover/ghost handling is absent; suspend/resume manipulate the clock directly under the input mutex and assume register programming can simply be restored.
- Study notes: device is only configured/enabled on input open; the IRQ handler tracks previously pressed `key1`/`key2` to generate releases when the hardware changes from 2-key to 1-key or no-key states.
