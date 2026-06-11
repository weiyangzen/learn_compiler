# Research: sources/bpf-next/drivers/i2c/busses/i2c-st.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-st.c`
- Purpose: STMicroelectronics SSC-based I2C master driver with explicit timing programming, FIFO-driven interrupt transfers, bus recovery, and pinctrl-aware suspend/resume.
- Important symbols/config: `struct st_i2c_dev` stores adapter/clock/timings/current client state; `i2c_timings[]` encodes standard/fast mode requirements; `st_i2c_hw_config()` computes SSC timing registers from clock rate and deglitch values; `st_i2c_xfer_msg()` primes FIFOs and waits for completion; `st_i2c_isr_thread()` handles FIFO-empty, NACK, arbitration-loss, STOP, and repeated-start events. DT properties `clock-frequency`, `st,i2c-min-scl-pulse-width-us`, and `st,i2c-min-sda-pulse-width-us` matter.
- Dependencies/integration: Integrates with I2C core, OF resource/IRQ lookup, pinctrl PM helpers, and `i2c_bus_recovery_info`. Recovery repurposes the dual-role SSC block as SPI-like clock generator to pulse the bus.
- Risks/study notes: Read path is subtle: it discards the echoed address, toggles ACK generation near the final bytes, and switches interrupt masks mid-transfer. Timings are derived from `ns_per_clk = HZ_PER_GHZ / rate`, so clock source correctness directly affects bus compliance. Bus recovery returns `-EBUSY` after recovery attempt, so callers should expect retry-style behavior.
