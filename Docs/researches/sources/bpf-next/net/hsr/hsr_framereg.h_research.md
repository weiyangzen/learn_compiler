# Research: sources/bpf-next/net/hsr/hsr_framereg.h

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_framereg.h`
- Purpose: shared data structures and helpers for frame registration and duplicate detection.
- Important symbols: `struct hsr_frame_info`, `struct hsr_seq_block`, `struct hsr_node`, sequence-block macros, and exported APIs for node lookup/pruning/registration.
- Dependencies/integration: used across forwarding, device, and netlink-facing HSR code.
- Risks/study notes: `struct hsr_seq_block` uses a pseudo-flexible 2D bitmap layout sized by `hsr_seq_block_size(node)`, so callers must respect `seq_port_cnt`. Constants such as `HSR_SEQ_BLOCK_SHIFT` and `HSR_MAX_SEQ_BLOCKS` define duplicate-discard memory/performance behavior.
