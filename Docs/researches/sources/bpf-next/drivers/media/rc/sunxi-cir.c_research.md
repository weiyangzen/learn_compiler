# Research: sources/bpf-next/drivers/media/rc/sunxi-cir.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/sunxi-cir.c`
- Purpose: raw IR receiver driver for Allwinner sunXi SoCs, with SoC-specific FIFO sizes and optional reset handling.
- Important symbols: register/bit definitions for control, RX FIFO, interrupt state, and CIR sample config; `struct sunxi_ir_quirks` and `struct sunxi_ir`.
- Receive path: `sunxi_ir_irq()` clears interrupt status, drains FIFO bytes into `ir_raw_event_store_with_filter()` using each byte’s top bit as pulse/space and low 7 bits as sample count, handles overflow via `ir_raw_event_overflow()`, and marks idle on packet-end interrupts.
- Timeout handling: `sunxi_ir_set_timeout()` converts user-visible microseconds to/from hardware idle-threshold units with `sunxi_usec_to_ithr()` and `sunxi_ithr_to_usec()`, then programs `SUNXI_IR_CIR_REG`.
- Hardware init: clock/reset enable, CIR mode selection, timeout/noise programming, input inversion, FIFO interrupt thresholds, and global/RX enable.
- Integration role: probe reads DT-compatible quirks, clocks, optional `clock-frequency`, optional `linux,rc-map-name`, allocates `RC_DRIVER_IR_RAW`, sets resolution and timeout bounds from the base clock, registers the rc device, requests IRQ, then initializes hardware.
- Dependencies: DT matching, clock/reset frameworks, platform I/O mapping, PM suspend/resume, and `rc-core`.
- Risks: timeout range is limited by 8-bit hardware threshold math; packet-end and FIFO-available IRQs share one handler path; removal calls `rc_free_device()` before `sunxi_ir_hw_exit()`, so later hardware shutdown still dereferences driver data rather than the rc device.
- Study notes: understand the sample-clock math; `rx_resolution` and timeout bounds are derived from the configured IR clock rather than fixed constants.
