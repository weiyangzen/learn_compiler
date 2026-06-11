# Research: sources/bpf-next/drivers/misc/altera-stapl/altera-lpt.c

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/altera-stapl/altera-lpt.c`
Purpose: optional ByteBlaster-style parallel-port JTAG transport.
Important symbols: `netup_jtag_io_lpt()` toggles TMS/TDI/TCK and optionally samples TDO; `lpt_hardware_initialized` performs one-time control-port setup.
Dependencies: raw x86-style port I/O via `inb/outb`.
Integration role: fallback `jtag_io` provider when no custom transport callback is supplied and `CONFIG_HAS_IOPORT` is enabled.
Risks: uses hardcoded `0x378` base semantics and ignores the `device` argument, so it is tightly bound to legacy hardware assumptions.
Study notes: initialization flips control bits once, then every transfer clocks low-high-low on the data port.
