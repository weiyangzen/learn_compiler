# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-i2c.c

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-i2c.c`
Purpose: custom I2C stack plus subdevice instantiation logic. It supports both a bespoke polled bit-banging implementation and fallback to `i2c-algo-bit`, motivated by historical bus/IR reliability issues.

Important symbols/configuration:
- Address and device-name tables `hw_addrs[]` / `hw_devicenames[]` must stay aligned with `IVTV_HW_*` bits.
- `ivtv_i2c_new_ir` and `ivtv_i2c_new_ir_legacy` instantiate IR receiver devices with board-specific `IR_i2c_init_data`.
- `ivtv_i2c_register` registers tuner, IR, and non-tuner I2C subdevices, including CX25840 platform data.
- `ivtv_find_hw` looks up registered subdevs by `grp_id`.
- Low-level custom I2C engine: `ivtv_setscl`, `ivtv_setsda`, `ivtv_ack`, `ivtv_sendbyte`, `ivtv_readbyte`, `ivtv_start`, `ivtv_stop`, `ivtv_write`, `ivtv_read`, `ivtv_xfer`.
- `init_ivtv_i2c` selects new-vs-old algorithm via module/card options, configures the adapter/client, and registers the bus.

Dependencies/integration:
- Depends on card metadata (`card_i2c`, `pvr150_workaround`, `card_name`) and V4L2 subdevice registration.
- Used by probe to expose all auxiliary chips; later all routing/control calls go through those registered subdevices.

Risks:
- Table ordering is critical: hardware bit positions, I2C addresses, and device names are coupled manually.
- Custom bus timing uses polling loops rather than explicit delays; portability and failure behavior are hardware-sensitive by design.
- Legacy IR probing intentionally collides with some possible addresses and is only safe after other desired devices are registered.
- `newi2c` reopen behavior for IR-blaster support changes active bus implementation after EEPROM parsing.

Study notes:
- This file is both bus driver and board-subdevice factory.
- The tuner path is special: radio, demod, and TV probe address lists are separate and card-specific.
