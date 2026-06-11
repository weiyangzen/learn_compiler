# Research: sources/bpf-next/drivers/i2c/busses/i2c-cgbc.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-cgbc.c`
- Purpose: Congatec board-controller-backed I2C bus driver that proxies I2C commands through an MFD command channel instead of direct MMIO.
- Important symbols/config: frequency encoding helpers, state machine `enum cgbc_i2c_state`, command builder `cgbc_i2c_xfer_to_cmd()`, transfer loop `cgbc_i2c_xfer_msg()/xfer()`, bus IDs `0` and `4`, read/write chunk limits `31/32` bytes.
- Dependencies/integration: depends on `struct cgbc_device_data` and `cgbc_command()` from the MFD layer; creates two numbered adapters from static templates; frequency comes from controller command protocol, not standard clocks.
- Risks/study notes: large messages are manually split and statefully resumed with `pos`; repeated-start behavior is synthesized by command flags and state transitions, especially when switching from write to read; timeout logic is outer-loop jiffies-based plus per-read polling based on calculated bus frequency.
