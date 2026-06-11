# Research: sources/bpf-next/drivers/i2c/busses/i2c-cadence.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-cadence.c`
- Purpose: Cadence I2C controller driver with master mode, optional slave mode, runtime PM, reset handling, clock-change notifier support, transfer-size auto-detection, and special workarounds for HOLD-bit errata.
- Important symbols/config: `cdns_i2c_init()`, `cdns_i2c_master_common_xfer()`, `cdns_i2c_process_msg()`, `cdns_i2c_mrecv()/msend()`, `cdns_i2c_calc_divs()/setclk()`, slave-mode helpers under `CONFIG_I2C_SLAVE`, quirk `CDNS_I2C_BROKEN_HOLD_BIT` for `cdns,i2c-r1p10`.
- Dependencies/integration: combines MMIO, runtime/system PM, `reset_control`, `clk_notifier`, optional pinctrl-backed bus recovery, OF `clock-frequency` and `fifo-depth`, and I2C core slave callbacks.
- Risks/study notes: large receive transfers rely on rewriting `XFER_SIZE` before it reaches zero; broken-HOLD hardware forbids repeated-start after a receive message and disables atomic xfers; atomic and threaded paths are separate enough that both need review when debugging transfer bugs.
