# Research: sources/bpf-next/drivers/ata/pata_parport/epat.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/epat.c`
Shuttle EPAT/EP1284 protocol driver, including optional support for newer c7/c8 chips via module param `epatc8` or `CONFIG_PATA_PARPORT_EPATC8`. Key symbols are `cont_map`, EPAT-native helper macros `WR/RR` and `WRi/RRi`, initialization through `CPP()`, and `epat_test_proto()` which actively validates register and data paths. It depends on the generic parport core and raw I/O macros; integration uses custom `module_init`/`module_exit` so it can force-enable `epatc8` from config. Risks/study notes: the file itself contains a FIXME about multiple EPATs on one chain, and several read/write paths special-case the last byte or mode tail handling, which is easy to break.
