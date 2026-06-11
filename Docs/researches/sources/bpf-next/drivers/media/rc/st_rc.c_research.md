# Research: sources/bpf-next/drivers/media/rc/st_rc.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/st_rc.c`
- Purpose: raw IR/UHF receiver driver for STMicroelectronics platforms using an SoC IR block with configurable clocking, reset, and wake IRQ support.
- Important symbols: `struct st_rc_device`, register offsets `IRB_*`, interrupt bits, `MAX_SYMB_TIME`, `IRB_SAMPLE_FREQ`, and helper `st_rc_send_lirc_timeout()`.
- Receive path: `st_rc_rx_interrupt()` drains hardware FIFO/status until empty or 10 ms budget expires, converts each hardware tuple of `mark` (`IRB_RX_ON`) and total symbol (`IRB_RX_SYS`) into standard pulse+space events, compensates for clock overrun via `sample_mult/sample_div`, handles overflow, and emits a timeout for the last symbol.
- Hardware init: `st_rc_hardware_init()` deasserts reset, enables the clock, programs sampling divisor and max symbol period, tracks overclocking adjustment factors, and inverts RX polarity.
- Integration role: `st_rc_probe()` requires DT `rx-mode` (`"uhf"` or `"infrared"`), allocates `RC_DRIVER_IR_RAW`, sets `rx_resolution=100`, timeout to `MAX_SYMB_TIME`, wires open/close handlers, requests IRQ, and enables wake support.
- Dependencies: clocks, reset controller, DT property parsing, wake IRQ helpers, and `rc-core` raw receive path.
- Risks: overclock compensation is integer-scaled and approximate; IRQ handler emits raw events directly without `*_with_filter`; probe does not use devm allocation for `rc_dev`, so cleanup relies on explicit unregister/free paths.
- Study notes: the big comment explaining ST symbol timing is important; this hardware reports mark duration and total symbol duration, not pulse/space directly.
