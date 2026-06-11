# Research: sources/bpf-next/drivers/tty/serial/8250/8250_uniphier.c

Source group: `group-003379-a7cc5a864ada`
Grouped report: `Docs/researches/groups/group-003379-a7cc5a864ada_research.md`

## `sources/bpf-next/drivers/tty/serial/8250/8250_uniphier.c`
- Purpose: UniPhier-specific 8250 wrapper for a UART with 32-bit MMIO and a partially incompatible register map.
- Important symbols/config: custom accessors `uniphier_serial_in/out()` remap `SCR`, `FCR`, `LCR`, `MCR`, and strip `UART_LCR_DLAB` because the divisor latch lives in separate register `UNIPHIER_UART_DLR`. `struct uniphier8250_priv` carries line, clock, and an `atomic_write_lock` used when multiple logical registers share one 32-bit word. Probe sets `PORT_16550A`, `UPIO_MEM32`, fixed port/type flags, FIFO size 64, and `UART_CAP_FIFO`, optionally `UART_CAP_AFE` from DT `auto-flow-control`.
- Dependencies: clock framework, OF match (`"socionext,uniphier-uart"`), platform MMIO mapping, earlycon support via `OF_EARLYCON_DECLARE`, and generic 8250 suspend/resume helpers.
- Integration role: adapts a nearly-8250 IP block into the common core by overriding only the register accessor/divisor surface. Once registered, generic 8250 termios, IRQ, console, and startup code handle the rest.
- Risks: because `FCR`/`CHAR` and `LCR`/`MCR` share 32-bit addresses, correctness depends on the private spinlock around read-modify-write sequences. Any path that bypassed these callbacks would corrupt neighboring fields. The early console intentionally leaves the divisor untouched and trusts the bootloader.
- Study notes: this is a good case study for how far the generic core can stretch when DLAB semantics and register packing differ, as long as accessors preserve the expected byte-level abstraction.
