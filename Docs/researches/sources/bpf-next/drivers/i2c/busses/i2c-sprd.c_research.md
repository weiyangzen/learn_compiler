# Research: sources/bpf-next/drivers/i2c/busses/i2c-sprd.c

Source group: `group-001915-14c1e1653c46`
Grouped report: `Docs/researches/groups/group-001915-14c1e1653c46_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-sprd.c`
- Purpose: Spreadtrum/Unisoc platform I2C controller driver implementing `i2c_algorithm` master transfers over a FIFO-and-interrupt engine, with runtime PM and DT probe for `"sprd,sc9860-i2c"`.
- Important symbols/config: `struct sprd_i2c` holds adapter/MMIO/clock/current message state; `sprd_i2c_handle_msg()` sets address/count/mode/STOP behavior then waits on `complete`; `sprd_i2c_isr()` is the hard IRQ that clears status/interrupt enables and wakes the thread; `sprd_i2c_isr_thread()` advances FIFO transfers, converts missing ACK to `-EIO`, and completes the transaction. Only `100 kHz` and `400 kHz` are accepted from `clock-frequency`.
- Dependencies/integration: Uses Linux I2C core, platform resources, OF alias numbering, threaded IRQs, clock framework, and runtime PM autosuspend. Clock setup depends on `"i2c"`, `"source"`, and `"enable"` clocks; bus timing is programmed into divider registers and re-applied on runtime resume.
- Risks/study notes: FIFO constants and thresholds are hardware-specific and drive partial-transfer behavior; STOP handling differs for reads vs writes and for last vs non-last messages; probe/remove/runtime-PM paths are tightly coupled to `clk_prepare_enable()` and `sprd_i2c_enable()`. Good follow-up is tracing ACK/IRQ clearing semantics because status bits are cleared by writing masked-back values, not by dedicated clear registers.
