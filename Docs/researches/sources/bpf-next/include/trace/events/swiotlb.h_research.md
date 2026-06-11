# Research: sources/bpf-next/include/trace/events/swiotlb.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/swiotlb.h`
- Purpose: single-event header for DMA bounce-buffer visibility in SWIOTLB.
- Important symbols/configuration: `swiotlb_bounced` records device name, effective DMA mask, bounced DMA address, size, and whether the bounce was forced via `is_swiotlb_force_bounce(dev)`.
- Dependencies/integration/risk/study notes: depends on device DMA metadata and SWIOTLB policy helpers. This is a small but important tracepoint for diagnosing why devices fall back to bounce buffering.
