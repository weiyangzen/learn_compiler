# Research: sources/bpf-next/drivers/parport/ieee1284_ops.c

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parport/ieee1284_ops.c`
- Purpose: generic implementations of IEEE 1284 transfer operations used by low-level drivers when they lack specialized hardware routines.
- Important symbols/config:
  `parport_ieee1284_write_compat()` handles classic forward writes with timeout/yield behavior.
  `parport_ieee1284_read_nibble()` and `parport_ieee1284_read_byte()` implement reverse transfers.
  `parport_ieee1284_ecp_*` implement ECP forward/reverse data and command channels, including direction changes and RLE handling.
  `parport_ieee1284_epp_*` implement software EPP transactions.
- Dependencies:
  parport ops such as read/write data/control/status, peripheral wait helpers from `ieee1284.c`, scheduler/signal support.
- Integration role: reusable protocol engine beneath hardware drivers like Amiga/Atari and likely PC/GSC ports when they wire these helpers into `struct parport_operations`.
- Risks:
  protocol code assumes low-level ops obey required side effects and polarity;
  ECP RLE/channel-command handling is subtle and easy to regress;
  several loops rely on precise timing and status semantics rather than explicit hardware capability discovery.
- Study notes:
  this file is architecture-agnostic by design;
  many low-level drivers simply assign these helpers directly in their ops tables.
