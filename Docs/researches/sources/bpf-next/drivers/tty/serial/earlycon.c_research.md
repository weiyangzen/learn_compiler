# Research: sources/bpf-next/drivers/tty/serial/earlycon.c

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/earlycon.c`
- Generic early console registration framework: parses kernel params/DT data, maps early UART MMIO, matches registered earlycon backends, and registers the boot console.
- Key symbols: singleton `early_con`/`early_console_dev`, `parse_options`, `register_earlycon`, `setup_earlycon`, `param_setup_earlycon`, and `of_setup_earlycon`.
- Dependencies/integration: console core, `uart_parse_earlycon`, optional fixed earlycon fixmap, DT flat-tree helpers, ACPI SPCR enable path, and linker-provided `__earlycon_table`.
- Risks/study notes: name parsing strips trailing digits into `console->index`; option parsing mutates `device->port` before backend setup; matching prefers entries with empty `compatible` first, then retries all entries; only some option forms pass the raw options string to backend `setup()`.
