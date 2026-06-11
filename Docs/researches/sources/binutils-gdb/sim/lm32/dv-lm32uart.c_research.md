# Research: sources/binutils-gdb/sim/lm32/dv-lm32uart.c

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/lm32/dv-lm32uart.c`
Purpose: handwritten LM32 UART peripheral model with MMIO registers, interrupt output, console-backed TX/RX, and very simple timing.

Important symbols/configuration: registers `RBR/THR`, `IER`, `IIR`, `LCR`, `MCR`, `LSR`, `MSR`, `DIV`; interrupt enable bits `LM32_UART_IER_RX_INT` and `LM32_UART_IER_TX_INT`; TX ready and RX ready status bits; `do_uart_tx_event` emits the buffered character via `printf`.

Dependencies: simulator hardware framework, `stdio.h`, `select()`/`timeval` for stdin polling, and LM32 sim headers.

Integration role: provides a usable console UART for LM32 simulated systems, including MMIO access and interrupt signaling.

Risks: RX path uses blocking `getchar()` once software reads RBR; TX output goes straight to host stdout with no buffering abstraction; only 32-bit MMIO accesses are supported; the visible code mostly implements TX interrupts, with RX interrupt enable defined but not obviously driven here; device state is not isolated from host terminal behavior.

Study notes: line control’s word-length bits are honored by masking the transmitted character before printing. `select()` on `stdin` is used to synthesize `LSR_RX_RDY`.
