# Research: sources/bpf-next/arch/xtensa/platforms/iss/console.c

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/console.c`
- Purpose: simulator-backed serial TTY driver and optional serial console.
- Key symbols/config: `rs_open/close/write/poll` implement a polled TTY around `simc_*` calls; a timer drives receive polling every `HZ/10`. `rs_init()` allocates/registers a one-line `ttyS` driver, and `iss_console_init()` registers a console on top.
- Dependencies/integration: depends on ISS `simcall` I/O, Linux TTY core, and timer infrastructure.
- Risks/study notes: this is not an interrupt-driven UART; periodic polling means latency and throughput characteristics are simulator-driven. The init ordering comment explains why `late_initcall` is used instead of the usual driver init path.
