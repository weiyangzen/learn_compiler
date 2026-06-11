# Research: sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-input.c

Source group: `group-002245-0c0ce6128144`
Grouped report: `Docs/researches/groups/group-002245-0c0ce6128144_research.md`

## `sources/bpf-next/drivers/media/usb/cx231xx/cx231xx-input.c`
- Purpose: IR glue for boards that use an external I2C IR microcontroller instead of the cx231xx on-chip IR block.
- Important symbols/config: `get_key_isdbt()` polling callback; `cx231xx_ir_init()` and `cx231xx_ir_exit()`; fixed I2C device type `"ir_video"` at address `0x30`; `RC_DRIVER_SCANCODE` device setup with `scancode_mask = 0xff` and `RC_PROTO_BIT_NEC`.
- Dependencies: rc-core/IR I2C support (`request_module("ir-kbd-i2c")`, `rc_allocate_device`, `i2c_new_client_device`); board metadata from `cx231xx_boards[]`; logical bus lookup via `cx231xx_get_i2c_adap()`.
- Integration role: optional per-board input initialization that binds an external I2C RC decoder using board-specific `rc_map_name` and `ir_i2c_master`.
- Risks: `cx231xx_ir_init()` does not check whether `i2c_new_client_device()` succeeded and still returns `0`; the comment says `0xfe` means “button still held” but the implementation only filters `0xff`, so `0xfe` becomes a real scancode after `bitrev8()`.
- Study notes: the driver treats the external controller as exposing only the NEC command byte, not full address+command framing; `RC_PROTO_OTHER` is reported from `get_key_isdbt()` even though init advertises NEC bit support, so protocol interpretation is split between transport assumptions and reported scancode semantics.
