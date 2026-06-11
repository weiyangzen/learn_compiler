# Research: sources/bpf-next/drivers/platform/surface/aggregator/ssh_parser.h

Source group: `group-003077-83c503cf1918`
Grouped report: `Docs/researches/groups/group-003077-83c503cf1918_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/ssh_parser.h`
Declares parser APIs and lightweight buffer helpers in `struct sshp_buf` for allocating, filling from `kfifo`, dropping consumed bytes, and slicing spans. The helpers are intentionally low-level and trust the caller on bounds (`sshp_buf_span_from()` and `sshp_buf_drop()` do not validate offsets/lengths). Integration role is purely utility for RX assembly; study notes: buffer compaction is `memmove()`-based, so repeated partial parsing trades simplicity for copy cost.
