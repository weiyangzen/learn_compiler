# Research: sources/bpf-next/drivers/input/mouse/cyapa_gen3.c

Source group: `group-002026-5fbfe763299f`
Grouped report: `Docs/researches/groups/group-002026-5fbfe763299f_research.md`

## `sources/bpf-next/drivers/input/mouse/cyapa_gen3.c`
Purpose: Gen3 Cypress APA I2C/SMBus transport and protocol implementation for state detection, firmware update, power control, sysfs calibration/baseline, and input event decoding.

- Important symbols/config:
  `cyapa_reg_data`, `cyapa_touch`, and `gen3_write_block_cmd` describe the on-wire operational and bootloader packet layouts.
  `cyapa_i2c_cmds` and `cyapa_smbus_cmds` map generic `CYAPA_CMD_*` indices to transport-specific register/command encodings.
  Firmware layout constants (`CYAPA_FW_*`) hard-code a 30848-byte image with 2 header blocks and 480 data blocks.
- Dependencies:
  Heavy reliance on `cyapa.h` for shared enums/macros (`CYAPA_STATE_*`, `BL_*`, `OP_*`, `PWR_MODE_*`, `product_id`, `cyapa_poll_state`).
  Uses Linux I2C/SMBus helpers, input MT APIs, timing helpers, and unaligned endian helpers.
- Integration role:
  Exposes `cyapa_gen3_ops`, the Gen3 vtable used by the common Cyapa core.
  Bridges both SMBus and raw I2C register access through `cyapa_read_byte`, `cyapa_write_byte`, `cyapa_read_block`, then feeds parsed touches into the input subsystem.
- Behavior highlights:
  `cyapa_gen3_state_parse()` classifies operational vs bootloader states from register snapshots.
  Firmware update path is `check_fw` -> `bl_enter`/`bl_activate` -> `cyapa_gen3_do_fw_update()` -> `bl_exit`, with block checksums computed in software.
  `cyapa_gen3_set_power_mode()` includes wait-time logic tied to previous scan interval and optionally polls events during runtime PM transitions.
- Risks:
  Firmware image validation comments say checksums are little-endian, but extraction code uses `(hi << 8) | lo`; that is a notable endianness ambiguity worth checking against actual image format.
  `cyapa_gen3_write_buffer()` chunks writes into fixed 16-byte subcommands with offset bytes; any firmware/transport mismatch here breaks flashing.
  IRQ/event handlers reject unexpected status bytes aggressively, so transient malformed reads can surface as `-EINVAL`.
  Several ops are stubs returning `0` or `-EOPNOTSUPP` (`initialize`, `bl_initiate`, `empty_output_data`, proximity).
- Study notes:
  The main abstraction boundary is command-index indirection rather than direct register access.
  Gen3 differs from later generations by using simpler fixed register maps and explicit bootloader command packets instead of PIP/HID-style command framing.
