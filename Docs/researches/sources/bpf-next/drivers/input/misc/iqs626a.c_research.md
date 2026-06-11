# Research: sources/bpf-next/drivers/input/misc/iqs626a.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/iqs626a.c`
- Purpose: I2C input driver for Azoteq IQS626A, configuring capacitive/inductive channels plus Hall sensor and optional trackpad/gesture reporting. It can expose two input devices: keypad-like events and a trackpad.
- Important symbols/config: Large register/bitfield map (`IQS626_*`), channel/event descriptors (`iqs626_channels`, `iqs626_events`), packed register mirrors (`struct iqs626_sys_reg`, `struct iqs626_flags`), and per-device state in `struct iqs626_private`. Firmware properties are parsed from child fwnodes with many `azoteq,*` knobs that directly map into register fields.
- Dependencies: Linux I2C, regmap, input, touchscreen helpers, firmware node/property API, threaded IRQs, PM sleep ops. Endianness conversions matter because on-wire structs mix `__be16` and `__le16`.
- Integration role: `probe()` verifies product ID, snapshots default config from hardware, overlays DT/firmware properties via `iqs626_parse_prop()`, initializes input devices, requests IRQ, waits for ATI completion, then registers keypad. Runtime path is `iqs626_irq()` -> `iqs626_report()`, which also restores configuration after watchdog-triggered device reset.
- Risks: Configuration logic is dense and register-layout-specific; many fields are shared/overloaded between channel types, so DT mistakes can silently alter unrelated behavior. Event-mask semantics are inverted in places (mask bit cleared means enabled), which is easy to misread during maintenance. Trackpad mode splits into raw-coordinate vs gesture-key mode based on gesture mapping presence.
- Study notes: The main mental model is “read default register image, mutate per DT, write back whole config blob.” Channel parsing fans out through `iqs626_parse_channel()` into ATI/event/pin/trackpad helpers; suspend/resume manually force power modes around auto-mode switching.
