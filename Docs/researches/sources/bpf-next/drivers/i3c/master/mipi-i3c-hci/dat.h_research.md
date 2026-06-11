# Research: sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dat.h

Source group: `group-001919-1e5c17198b28`
Grouped report: `Docs/researches/groups/group-001919-1e5c17198b28_research.md`

## `sources/bpf-next/drivers/i3c/master/mipi-i3c-hci/dat.h`
- Purpose: shared DAT abstraction for HCI implementations that need software-managed Device Address Table entries.
- Important symbols: global DAT flags `DAT_0_I2C_DEVICE`, `DAT_0_SIR_REJECT`, `DAT_0_IBI_PAYLOAD`; vtable `struct hci_dat_ops`.
- Integration role: `core.c`, v1 command builders, and IBI enable/disable paths call this interface to allocate entries, program addresses, and restore table contents after reset.
- Study notes: only `mipi_i3c_hci_dat_v1` is declared, so the abstraction exists but current visible support is v1-specific.
