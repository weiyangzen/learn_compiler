# Research: sources/bpf-next/drivers/i2c/busses/i2c-nforce2.c

Source group: `group-001911-3918463718f3`
Grouped report: `Docs/researches/groups/group-001911-3918463718f3_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-nforce2.c`
- Purpose: PCI/IO-port SMBus driver for NVIDIA nForce2/3/4/5xx MCP chipsets, exposing up to two SMBus adapters from one PCI function.
- Core model: `struct nforce2_smbus` stores adapter metadata, I/O base/size, optional block-transfer support, and whether the chipset supports aborting hung transactions.
- Transaction flow: `nforce2_access()` programs ACPI EC-style SMBus registers (`PRTCL`, `ADDR`, `CMD`, `DATA`, `BCNT`), starts the operation, and polls `NVIDIA_SMB_STS` in `nforce2_check_status()`. Optional abort logic uses `NVIDIA_SMB_CTRL_ABORT`.
- Configuration/integration: probe supports both standard BARs and legacy PCI config registers (`NFORCE_PCI_SMB1/2`), claims I/O regions, applies a DMI blacklist to disable SMBus #2 on one known-bad board, and registers two `i2c_adapter`s if possible.
- Capabilities: SMBus-only path with `QUICK`, `BYTE`, `BYTE_DATA`, `WORD_DATA`, optional `BLOCK_DATA`, and PEC on supported transactions; no generic `I2C_FUNC_I2C`.
- Risks: the driver assumes there is only one nForce chipset instance providing two busses. Completion is pure polling with `msleep(1)` loops and a 100-iteration timeout. Recovery is limited to chipsets advertising abort support.
- Study notes: a straightforward example of a PCI SMBus host using legacy x86 port I/O and ACPI-style host-controller register semantics.
