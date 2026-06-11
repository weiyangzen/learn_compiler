# Research: sources/bpf-next/drivers/ata/pata_parport/aten.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/aten.c`
Low-level protocol backend for the ATEN EH-100 parallel-port IDE adapter, supporting only 4-bit and 8-bit modes. Important pieces are the `cont_map` register-space mapping, nibble decode helper `j44`, protocol callbacks for register/block I/O, and the final `struct pi_protocol aten`. It depends on `pata_parport.h` port-access macros and registers itself into the shared parport core with `module_pata_parport_driver(aten)`. Risks/study notes: no EPP support despite related EH-132 hardware existing, and all sequencing is fixed hardware-specific bit-banging with no defensive validation.
