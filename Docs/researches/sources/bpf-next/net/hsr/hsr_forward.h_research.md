# Research: sources/bpf-next/net/hsr/hsr_forward.h

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/hsr/hsr_forward.h`
- Purpose: internal interface for forwarding/tagging helpers.
- Important symbols: prototypes for `hsr_forward_skb()`, tag conversion helpers, drop checks, and frame-info fillers.
- Dependencies/integration: consumed by device and main logic; coupled to `struct hsr_frame_info` from `hsr_framereg.h`.
- Risks/study notes: no logic here; interface shape shows the protocol split between HSR and PRP implementations.
