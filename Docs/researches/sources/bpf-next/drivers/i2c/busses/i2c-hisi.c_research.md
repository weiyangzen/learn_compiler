# Research: sources/bpf-next/drivers/i2c/busses/i2c-hisi.c

Source group: `group-001909-fc7cf3d159e6`
Grouped report: `Docs/researches/groups/group-001909-fc7cf3d159e6_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-hisi.c`
- Purpose: HiSilicon Kunpeng I2C master driver using controller FIFOs and an IRQ-driven multi-message pipeline.
- Key symbols: `struct hisi_i2c_controller` keeps transfer indices for tx/rx message and buffer positions, current messages array, completion pointer, clock/timing data, and latched error bits; timing helpers `hisi_i2c_set_scl()` and `hisi_i2c_configure_bus()` program standard/fast/high-speed modes from firmware timings.
- Flow/dependencies: `hisi_i2c_xfer()` initializes controller state, starts transfer, then IRQ handler pushes TX command/data frames and drains RX FIFO until `TRANS_CPLT`; depends on `clk`, firmware timing parsing, `i2c_recover_bus`, and standard platform IRQ/MMIO plumbing.
- Risks/study notes: timeout/error path forcibly disables interrupts, synchronizes IRQ, and triggers bus recovery before returning `-EIO`; RX/TX progress is maintained in separate indices, so mixed read/write message sequences are easier to understand by following `hisi_i2c_xfer_msg()` and `hisi_i2c_read_rx_fifo()` together; only 10-bit master mode is advertised, no target mode.
