# Research: sources/bpf-next/drivers/hid/i2c-hid/i2c-hid.h

Source group: `group-001869-2fc327d68c81`
Grouped report: `Docs/researches/groups/group-001869-2fc327d68c81_research.md`

## `sources/bpf-next/drivers/hid/i2c-hid/i2c-hid.h`
- Purpose: shared interface between the I2C HID core and its DMI / platform frontends.
- Important symbols: DMI override helper prototypes with `#ifdef CONFIG_DMI` stubs; `struct i2chid_ops` defines optional `power_up`, `power_down`, `shutdown_tail`, and `restore_sequence`.
- Integration role: frontends implement `i2chid_ops`; core calls them around probe, suspend, shutdown, and restore.
- Dependencies: `linux/i2c.h`; `struct i2c_hid_desc` is only forward-declared here and defined in the core/DMI source.
- Risks: header-level forward declaration means binary/layout coupling is implicit; callers must stay consistent with the descriptor definition.
- Study notes: this file is the contract boundary for the whole `drivers/hid/i2c-hid/` subtree.
