# Research: sources/bpf-next/drivers/ata/pata_parport/pata_parport.h

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/pata_parport.h`
ABI-style internal header defining the contract between the shared parport ATA core and protocol backends. Important symbols are `struct pi_adapter`, `struct pi_protocol`, the raw port-access macros (`w0/r0`, `w4w/r4w`, etc.), delay injection via `pi->delay`, and the helper macro `module_pata_parport_driver()`. Dependencies are minimal beyond libata types and the surrounding module/device infrastructure. Study notes: protocol backends rely heavily on these macros, so timing, port width, and buffer alignment assumptions are effectively encoded here.
