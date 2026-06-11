# Research: sources/bpf-next/drivers/i2c/busses/i2c-k1.c

Source group: `group-001910-22f521b83b77`
Grouped report: `Docs/researches/groups/group-001910-22f521b83b77_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-k1.c`
- Purpose: SpacemiT K1 SoC I2C driver with normal interrupt-driven transfers plus atomic/PIO fallback for `xfer_atomic`.
- Important symbols/config: `struct spacemit_i2c_dev` tracks current message list, byte progress, transfer state machine, completion, and `use_pio`; `spacemit_i2c_init()`, `spacemit_i2c_start()`, and `spacemit_i2c_handle_state()` drive the controller.
- Dependencies/integration: DT/platform driver, two clocks (`func`, `bus`), optional reset control, register polling helpers for PIO/atomic mode, and explicit bus reset logic using `IBMR`/`IRCR`.
- Risks/study notes: this driver mixes interrupt and polling semantics, so state transitions must stay consistent across both; timeout calculation is per-message and frequency-derived; bus recovery is controller-specific and can reset clocks up to 9 times when SDA/SCL look stuck.
