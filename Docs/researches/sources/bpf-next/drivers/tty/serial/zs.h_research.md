# Research: sources/bpf-next/drivers/tty/serial/zs.h

Source group: `group-003390-e65b13446af5`
Grouped report: `Docs/researches/groups/group-003390-e65b13446af5_research.md`

## `sources/bpf-next/drivers/tty/serial/zs.h`
- Purpose: shared internal/header definitions for the DECstation Z85C30 driver.
- Important types: `struct zs_port` embeds `uart_port` plus cached SCC register image, modem state, break bookkeeping, and selected clock mode; `struct zs_scc` groups two ports with a lock, IRQ guard, and one-time initialization state.
- Important configuration helpers: `ZS_BRG_TO_BPS()` and `ZS_BPS_TO_BRG()` convert between baud-rate generator constants and bit rates using the SCC clock formula.
- Register ABI coverage is comprehensive: write-register indices `R0`..`R15`, read/write bit definitions for interrupt control, RX/TX enable, framing/parity/stop-bit modes, modem control, BRG source, loopback, break, and interrupt-pending flags.
- Integration role: this header is the hardware contract for `zs.c`; the implementation stores desired register programming in `zs_port.regs[]` using these bit macros and replays them into the SCC.
- Study notes: the header also documents the asymmetry between write and read register meanings, which is essential because the driver frequently translates termios/modem state into cached write-register bits and IRQ handlers decode separate read-register status bits.
- Risk: many symbols are low-level SCC protocol bits with overloaded meanings across sync/async modes; changes need discipline because the driver assumes these constants exactly match the Z85C30 programming model.
