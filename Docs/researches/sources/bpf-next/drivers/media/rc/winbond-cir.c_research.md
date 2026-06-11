# Research: sources/bpf-next/drivers/media/rc/winbond-cir.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/winbond-cir.c`
- Purpose: full-featured Winbond Super-I/O CIR driver supporting raw RX, raw TX, wake-on-CIR matching, and carrier reporting.
- Important symbols: large register map for wake, enhanced-function, and banked SP3 UART blocks; `struct wbcir_data`; RX/TX state enums; supported wake protocols enum; module params `invert` and `txandrx`.
- Receive path: banked UART RX FIFO bytes are decoded in `wbcir_irq_rx()` as run-length-coded 10 us or 2 us units depending on carrier-report mode; idle transitions are managed via `wbcir_idle_rx()`, which can also finalize carrier measurement.
- Carrier reporting: `wbcir_set_carrier_report()` reprograms sampling resolution and oversampling, resets the enhanced counter, and `wbcir_carrier_report()` converts counter/pulse duration into a measured carrier event.
- Transmit path: `wbcir_tx()` converts user durations to 10 us units, stores them in `txbuf`, and `wbcir_irq_tx()` fills the hardware FIFO in interrupt context using run-length encoded bytes and end-of-transmission signaling.
- Wakeup handling: `wbcir_shutdown()` translates supported wake scancode filters for RC5, NEC-family, and RC6-family into match/mask byte arrays in wake registers, or disables wake matching if the current configuration is unsupported.
- Integration role: probe allocates an `RC_DRIVER_IR_RAW` device with RX/TX/carrier-report/wakeup callbacks, registers LED feedback, claims three I/O regions plus IRQ, initializes hardware banks, and enables wake capability.
- Risks: complex banked register programming and shared IRQ-state machine make suspend/resume and TX/RX concurrency subtle; only one TX output mask bit may be active; wake encoding is protocol-specific and only supports a limited set of protocols.
- Study notes: split study into three planes: SP3 banked runtime IR path, enhanced-function carrier/TX helpers, and CEIR wake-matcher programming in `wbcir_shutdown()`.
