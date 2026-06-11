# Research: sources/bpf-next/drivers/ata/pata_parport/epia.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/epia.c`
Older Shuttle EPIA protocol backend, predecessor to EPAT, with nibble/5:3/byte/EPP modes. Important pieces are `epia_read_regr()`/`epia_write_regr()`, unclear register `0x84` handling for transfer sizing, `epia_test_proto()`, and `epia_connect()`’s mode-dependent startup sequence. It integrates through the common `pi_protocol` interface and `module_pata_parport_driver(epia)`. Risks/study notes: the comment explicitly says some hardware behavior is unclear, size-dependent `0x84` programming is magic, and block I/O paths rely on non-obvious phase toggling.
