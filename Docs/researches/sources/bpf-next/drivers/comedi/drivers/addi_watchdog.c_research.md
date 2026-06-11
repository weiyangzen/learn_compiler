# Research: sources/bpf-next/drivers/comedi/drivers/addi_watchdog.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/addi_watchdog.c`
- Purpose: shared COMEDI watchdog subdevice implementation for ADDI boards using the common TCW watchdog block.
- Key symbols: `struct addi_watchdog_private`, `addi_watchdog_insn_config()`, `addi_watchdog_insn_read()`, `addi_watchdog_insn_write()`, exported helpers `addi_watchdog_reset()` and `addi_watchdog_init()`.
- Dependencies: COMEDI core, shared TCW register map, and board drivers that provide the watchdog I/O base.
- Integration role: board drivers call `addi_watchdog_init()` on a subdevice instead of duplicating watchdog logic; config uses `INSN_CONFIG_ARM` / `DISARM`, reads status register, and “pings” via writes with `ADDI_TCW_CTRL_TRIG`.
- Risks: timeout units are hard-coded as 20 ms per reload step in a log message; if a board’s watchdog timebase differs, userspace-visible messaging becomes misleading.
