# Research: sources/bpf-next/drivers/tty/serial/mvebu-uart.c

Source group: `group-003384-ab721d841f6d`
Grouped report: `Docs/researches/groups/group-003384-ab721d841f6d_research.md`

## `sources/bpf-next/drivers/tty/serial/mvebu-uart.c`
Purpose: Marvell Armada 3700 UART driver plus a companion clock-provider driver that manages the shared UART parent-clock/divider fabric.

Important symbols/configuration:
- Two UART register layouts are supported through `struct mvebu_uart_driver_data`: standard and extended variants (`uart_std_driver_data`, `uart_ext_driver_data`).
- Per-port runtime object `struct mvebu_uart` stores `uart_port`, optional clock, one or two IRQs, and PM register snapshots.
- `mvebu_uart_baud_rate_set()` programs `UART_BRDV` and `UART_OSAMP`, with careful handling of default x16 vs fractional divisors.
- TX/RX interrupt enable/status bits vary by variant and are abstracted via `UART_*` access macros and per-variant flags.
- Console support includes earlycon and regular console; regular console explicitly disables/restores interrupt sources around writes.
- Separate clock-provider code (`mvebu_uart_clock_*`) exports `uart_1`/`uart_2` clocks and reprograms the shared UART1 clock-control register while preserving live baud rates on both ports.

Dependencies:
- Serial core, tty layer, OF/platform/clk frameworks, `readl_poll_timeout_atomic` for console waits.
- DT compatibles: UARTs use `"marvell,armada-3700-uart"` / `-uart-ext`; clock provider uses `"marvell,armada-3700-uart-clock"`.

Integration role:
- Registers `ttyMV*` UARTs and also a platform clock provider in the same translation unit.
- Probe handles both legacy single-IRQ bindings and newer named RX/TX IRQ bindings.
- Clock provider selects a usable parent clock/divisor combination and exposes child clocks to the UART devices.

Risks:
- Shared `UART_BRDV` ownership between UART1 baud divisor and common clock-selection bits is subtle; the global spinlock is critical.
- The clock-provider `prepare()` path mutates live divisors to preserve baud rate across parent-clock switching; cross-port correctness depends on both register snapshots and the assumption of one-time configuration.
- Termios support is intentionally narrow: only baud, `CREAD`, `INPCK`, `IGNPAR` are meaningfully applied; other framing options are preserved from `old`.
- Extended UART requires explicit clearing of break/error bits after RX reads to avoid interrupt loops.

Study notes:
- This file is really two drivers: UART and UART-clock. They are coupled by shared register semantics and `mvebu_uart_lock`.
- For the UART side, startup/shutdown and `mvebu_uart_rx_chars()` are the main behavior centers.
- For the clock side, `mvebu_uart_clock_prepare()` is the key routine; it explains the hardware-sharing problem and its workaround.
