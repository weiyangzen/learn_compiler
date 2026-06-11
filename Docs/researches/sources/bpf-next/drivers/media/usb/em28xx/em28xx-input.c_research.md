# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-input.c

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-input.c`
- Purpose: IR/input extension for `em28xx`; supports both external I2C IR receivers and internal bridge polling, plus board-defined non-IR buttons like snapshot/illumination.
- Important symbols: `struct em28xx_IR`; external decoders `em28xx_get_key_*`; internal pollers `default_polling_getkey()` and `em2874_polling_getkey()`; protocol switching in `em28xx_ir_change_protocol()`; delayed-work loops `em28xx_ir_work()` and `em28xx_query_buttons()`.
- Dependencies/integration: built on rc-core, input core, and `em28xx` register/I2C helpers; button handling also consumes board LED/button metadata from `struct em28xx_board` in [em28xx.h](sources/bpf-next/drivers/media/usb/em28xx/em28xx.h).
- Risks/study notes: a visible bug candidate is `em28xx_probe_i2c_ir()` returning `-ENODEV` while `em28xx_ir_init()` only treats `0` as failure, so a missing I2C IR device may flow through as an invalid 16-bit address. Also verify rc-core ownership semantics around `rc_unregister_device()` followed by `rc_free_device()`, and note the driver relies on polling rather than interrupts throughout.
