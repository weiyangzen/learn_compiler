# Research: sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-i2c.c

Source group: `group-002265-829c31fbadc4`
Grouped report: `Docs/researches/groups/group-002265-829c31fbadc4_research.md`

## `sources/bpf-next/drivers/media/usb/hdpvr/hdpvr-i2c.c`
**Purpose:** USB-to-I2C bridge for the HD PVR, plus IR receiver client registration. **Key symbols/config:** `hdpvr_i2c_read()`, `hdpvr_i2c_write()`, `hdpvr_transfer()`, `hdpvr_register_i2c_adapter()`, `hdpvr_register_ir_i2c()`; request types `REQTYPE_I2C_READ/WRITE`. **Deps/integration:** compiled only with `CONFIG_I2C`; exposes an `i2c_adapter` backed by USB control messages and registers an `ir_z8f0811_hdpvr` client. **Risks:** only supports simple read/write and write-then-read patterns, enforced by `i2c_adapter_quirks`; uses hardcoded bus/address magic during IR activation. **Study notes:** this is the bridge used by the tuner/IR side, not the MPEG streaming path.
