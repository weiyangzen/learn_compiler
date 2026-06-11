# Research: sources/bpf-next/drivers/i2c/busses/i2c-pasemi-core.c

Source group: `group-001912-0a9284e75dfa`
Grouped report: `Docs/researches/groups/group-001912-0a9284e75dfa_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pasemi-core.c`
- Purpose: shared PA Semi SMBus/I2C transaction engine for both PCI and non-PCI wrappers, using TX/RX FIFOs, status polling or IRQ completion, and both raw I2C and SMBus command emulation.
- Key symbols/config: controller/FIFO reset in `pasemi_reset()`, pre-transfer sanitation `pasemi_smb_clear()`, completion wait `pasemi_smb_waitready()`, raw I2C path `pasemi_i2c_xfer_msg()/pasemi_i2c_xfer()`, and SMBus opcode builder `pasemi_smb_xfer()`.
- Dependencies/integration/risk: integrates through `struct pasemi_smbus` from the header and exports common probe/IRQ helpers. Risk points are extensive manual FIFO programming, hardware-revision-sensitive `CTL_EN` behavior, read-after-length handling for block SMBus commands, and aggressive reset on any unexpected status.
