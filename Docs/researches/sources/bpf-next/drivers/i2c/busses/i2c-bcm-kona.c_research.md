# Research: sources/bpf-next/drivers/i2c/busses/i2c-bcm-kona.c

Source group: `group-001907-2e09848ac3ff`
Grouped report: `Docs/researches/groups/group-001907-2e09848ac3ff_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-bcm-kona.c`
- Purpose: Broadcom Kona I2C adapter using explicit controller commands, byte/FIFO transfers, optional high-speed mode handshaking, and clock-rate switching on a single external clock.
- Important symbols/config: command helpers `bcm_kona_send_i2c_cmd()`, FIFO read/write helpers, address phase helper `bcm_kona_i2c_do_addr()`, timing tables `std_cfg_table`/`hs_cfg_table`, supported `clock-frequency` values 100k/400k/1M/3.4M.
- Dependencies/integration: requires an external clock via `clk_set_rate()` and changes it dynamically when switching HS/std; exposes `I2C_FUNC_NOSTART` and 10-bit addressing; probe programs timing, IRQ, and controller idle state.
- Risks/study notes: transfer path power-cycles pad output and clocks on every xfer; HS mode is a protocol handshake plus clock retune, so failures can happen mid-transaction; many operations are strictly serialized through `wait_if_busy()` and completion waits.
