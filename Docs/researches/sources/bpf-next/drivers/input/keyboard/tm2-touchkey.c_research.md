# Research: sources/bpf-next/drivers/input/keyboard/tm2-touchkey.c

Source group: `group-002020-5edb8e2db2c1`
Grouped report: `Docs/researches/groups/group-002020-5edb8e2db2c1_research.md`

## `sources/bpf-next/drivers/input/keyboard/tm2-touchkey.c`
Samsung/Cypress touchkey driver for several close variants, combining I2C key events, regulator-managed power, and an LED class device for backlight control. Variant descriptors control register layout and whether LED commands are sent with or without an address register; DT may provide `linux,keycodes`, otherwise it defaults to two keys. Integration is via I2C with OF compatibles for tm2/midas/aries/tc360; notable caveat is that `TM2_TOUCHKEY_BIT_PRESS_EV` leads to reporting releases, so the protocol’s bit naming is counterintuitive in the visible code.
