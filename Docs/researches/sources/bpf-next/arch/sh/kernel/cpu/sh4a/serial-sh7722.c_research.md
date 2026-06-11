# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4a/serial-sh7722.c

Source group: `group-000881-0c9b2aeef55a`
Grouped report: `Docs/researches/groups/group-000881-0c9b2aeef55a_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4a/serial-sh7722.c`
Board-specific serial pin setup hook for SH7722 SCIF. `sh7722_sci_init_pins()` only handles the port at `mapbase == 0xffe00000`, rewrites `PSCR`, and conditionally enables modem-control pin usage depending on `CRTSCTS`; `sh7722_sci_port_ops` exposes the callback to SCI platform data. Dependency is the SCI core’s `plat_sci_port_ops` contract plus raw access to the pin-sharing register. Risk is narrow hardware coupling: only one port is special-cased, and `PSCR` bitfield handling is opaque without the datasheet.
