# Research: sources/bpf-next/drivers/i2c/busses/i2c-ccgx-ucsi.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-ccgx-ucsi.c`
- Purpose: tiny helper that instantiates a `ccgx-ucsi` I2C client device on an existing adapter.
- Important symbols/config: exported `i2c_new_ccgx_ucsi()`, fixed `info.type="ccgx-ucsi"`, fixed address `0x08`, optional `irq` and `software_node`.
- Dependencies/integration: meant for other kernel code to call, not a standalone adapter driver; wraps `i2c_new_client_device()` and exports GPL symbol visibility.
- Risks/study notes: no validation beyond what `i2c_new_client_device()` does; address and modalias are hard-coded ABI for users of this helper.
