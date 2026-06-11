# Research: sources/bpf-next/drivers/tty/serial/sunsab.c

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/sunsab.c`
Serial driver for Siemens SAB82532 dual-channel hardware, using a custom register map and a fairly stateful transmit engine. Core symbols are `struct uart_sunsab_port`, `receive_chars`, `transmit_chars`, `sunsab_convert_to_sab`, `calc_ebrg`, console setup, and probe/remove logic that instantiates two UART channels per device node. It depends on `sunsab.h` register definitions, `serial_core`, OF platform probing, and `suncore` helpers for minors and console termios. The most notable risks are the deferred register-write scheme via `cached_*` fields and `SAB82532_REGS_PENDING`, legacy comments documenting shutdown/power-down instability, and at least one visible suspicious write in `sunsab_stop_rx()` (`interrupt_mask1` written to `imr0`); good study order is startup, IRQ dispatch, termios conversion, then the cached-register idle path.
