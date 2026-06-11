# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-i2c.h

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-i2c.h`
Purpose: I2C subsystem interface for legacy IR probing, subdevice registration/lookup, and adapter lifecycle.

Important symbols/configuration:
- Declares `ivtv_i2c_new_ir_legacy`, `ivtv_i2c_register`, `ivtv_find_hw`, `init_ivtv_i2c`, `exit_ivtv_i2c`.

Dependencies/integration:
- Used by probe, card/module loading, and EEPROM-triggered I2C reopen logic.

Risks:
- Minimal header surface; most risk is in the custom implementation behind it.

Study notes:
- Useful map of the I2C subsystem’s public entry points inside ivtv.
