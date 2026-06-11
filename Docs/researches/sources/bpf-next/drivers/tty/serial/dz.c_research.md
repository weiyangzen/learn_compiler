# Research: sources/bpf-next/drivers/tty/serial/dz.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/dz.c`
- DECstation DZ quad-port serial driver using one shared mux/IRQ, per-line `uart_port`s, DEC-specific MMIO layout, and optional console support.
- Key symbols: `struct dz_mux`/`struct dz_port`, shared interrupt fanout (`dz_interrupt`, `dz_receive_chars`, `dz_transmit_chars`), register accessors `dz_in/dz_out`, and port lifecycle via `dz_request_port`, `dz_startup`, `dz_set_termios`, `dz_reset`.
- Dependencies/integration: DECstation platform globals (`dec_kn_slot_base`, `dec_interrupt`, `mips_machtype`, `IOASIC`), serial core, and shared MMIO/IRQ guards implemented with atomics across the four logical lines.
- Risks/study notes: modem control is partial and mostly meaningful only on the modem line; break handling is partly emulated; supported baud table tops out at 9600; shared register offsets (`DZ_RBUF`/`DZ_LPR`, `DZ_MSR`/`DZ_TDR`) make sequencing and mode state easy to misuse.
