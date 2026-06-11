# Research: sources/bpf-next/sound/drivers/mpu401/mpu401_uart.c

Source group: `group-004212-5d999dc399c4`
Grouped report: `Docs/researches/groups/group-004212-5d999dc399c4_research.md`

## `sources/bpf-next/sound/drivers/mpu401/mpu401_uart.c`
Purpose: Reusable MPU-401 UART-mode transport implementation for ALSA rawmidi, including port/MMIO accessors, interrupt/polling input/output handling, reset/command flow, and rawmidi open/trigger hooks.

Important symbols/configuration:
- Access helpers/macros: `snd_mpu401_input_avail`, `snd_mpu401_output_ready`, `mpu401_*_{port,mmio}`.
- Command/reset path: `snd_mpu401_uart_cmd`, `snd_mpu401_do_reset`.
- IRQ/timer paths: `snd_mpu401_uart_interrupt`, `snd_mpu401_uart_interrupt_tx`, timer fallback `snd_mpu401_uart_timer`, `snd_mpu401_uart_add_timer/remove_timer`.
- Rawmidi hooks: input/output `open`, `close`, `trigger`; data paths `snd_mpu401_uart_input_read`, `snd_mpu401_uart_output_write`.
- Exported constructor: `snd_mpu401_uart_new`.

Dependencies/integration:
- Consumed by `mpu401.c` and potentially other ALSA drivers needing MPU-401 UART transport.
- Depends on ALSA rawmidi core, IRQ/timer/resource APIs, and hardware constants/macros from `sound/mpu401.h`.

Integration role:
- Implements actual UART-mode MIDI byte transport, with polling fallback when no IRQ is available or TX IRQ support is absent.

Risks:
- Hardware interaction is polling-heavy; comments explicitly warn against expecting strong performance.
- Command/ack/reset sequences use timeouts and can fail noisily on marginal hardware.
- Timer-based fallback re-arms every jiffy and multiplexes input/output polling; latency and CPU overhead are inherent tradeoffs.
- Output path depends on repeated FIFO-ready polling and rawmidi transmit peek/ack sequencing.

Study notes:
- The key abstraction is `struct snd_mpu401`: this file fills its method table, locking, timer, and rawmidi callbacks.
- Understand the distinction between true IRQ-driven operation and `MPU401_INFO_USE_TIMER` polling fallback; many behavior branches hinge on that.
