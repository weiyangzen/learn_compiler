# Research: sources/bpf-next/drivers/hwmon/occ/p8_i2c.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/occ/p8_i2c.c`
- Purpose: POWER8 OCC transport driver using an I2C-connected on-chip control bridge (OCB) exposed to a BMC.
- Important symbols: `p8_i2c_occ_getscom()/putscom()` perform shifted-address SCOM reads/writes over I2C; `p8_i2c_occ_send_cmd()` writes the OCC command into SRAM, triggers attention, polls for completion, decodes OCC return codes, and fetches the full response.
- Configuration/dependencies: depends on an IBM-compatible I2C device and low-level OCB register/SRAM addresses (`OCB_ADDR`, `OCB_DATA1`, `OCB_DATA3`, `OCC_SRAM_ADDR_CMD/RESP`). It sets `powr_sample_time_us = 250` and poll data byte `0x10`.
- Integration role: fills the `occ->send_cmd` transport hook and then hands off everything else to `occ_setup()`.
- Risks: transport is timing/poll-loop based with fixed timeout/retry cadence; endian handling is delicate because SRAM/OCC framing and I2C transfer layout differ; includes `linux/fsi-occ.h` for OCC response constants even though transport is I2C.
- Study notes: best read after `common.c`; nearly all logic here is bus marshaling and OCC command lifecycle.
