# Research: sources/bpf-next/drivers/ata/pata_parport/comm.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_parport/comm.c`
Protocol implementation for the DataStor Commuter adapter, supporting nibble, byte, and EPP transfer modes. Core logic is in `comm_read_regr()`, `comm_write_regr()`, `comm_read_block()`, and `comm_write_block()`, with `P1`/`P2` macros encoding the adapter handshake. It depends on the generic `pi_protocol` hooks and `pata_parport.h` macros. Study notes: write paths intentionally byte-swap (`k ^ 1`, `swab16`) to match device ordering, so endian/packing behavior is essential when reading the code.
