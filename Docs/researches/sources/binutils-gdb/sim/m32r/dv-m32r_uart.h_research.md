# Research: sources/binutils-gdb/sim/m32r/dv-m32r_uart.h

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/dv-m32r_uart.h`
Purpose: board-dependent UART MMIO constants and status-bit definitions.

Important symbols/configuration: compile-time address selection via `#ifdef M32R_EVA`; otherwise defaults to MSA2000 addresses. Exposes `UART_BASE_ADDR`, `UART_INCHAR_ADDR`, `UART_OUTCHAR_ADDR`, `UART_STATUS_ADDR`, and readiness bits `UART_INPUT_READY`/`UART_OUTPUT_READY`. `UART_INPUT_READY0` marks inverted input-ready polarity for EVA.

Dependencies: consumed by `dv-m32r_uart.c`.

Integration role: defines the guest-visible UART register map for the simulator’s serial device model.

Risks: board selection is compile-time only, and the comments admit these addresses should move into configuration rather than headers. EVA is marked “no longer supported” but still shapes code paths.

Study notes: the header reveals that the simulator currently hardcodes one board model’s UART layout instead of deriving it from a machine description.
