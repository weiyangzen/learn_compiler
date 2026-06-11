# Research: sources/bpf-next/drivers/ata/pata_parport/fit2.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/fit2.c`
Protocol driver for older Fidelity International Technology adapters (TransDisk 2000 / old 3000), supporting only 4-bit transfers. Core symbols are the simplified register accessors, `fit2_read_block()`/`fit2_write_block()`, and a minimal `pi_protocol` with `max_mode = 1`. It depends on the generic parport core and raw access macros. Main study note is the explicit limitation: control-register semantics are effectively missing, ALTSTATUS is aliased to STATUS, and IDE reset does not work on this hardware.
