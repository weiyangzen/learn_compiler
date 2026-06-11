# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2_avb.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2_avb.c`
- Purpose: wraps the Global2 AVB/PTP/TAI indirect register interface and publishes per-family `mv88e6xxx_avb_ops`.
- Important symbols: `mv88e6xxx_g2_avb_read()` supports up to four contiguous words per hardware snapshot; `mv88e6352_*` and `mv88e6390_*` variants differ in op encoding and special global port numbers.
- Integration: `hwtstamp.c` dispatches all low-level PTP register access through `chip->info->ops->avb_ops`, so these ops are the transport layer for timestamp hardware.
- Risks and study notes: callers must respect the read length limit and family-specific op encoding; this file only does register transport, not semantic decoding.
