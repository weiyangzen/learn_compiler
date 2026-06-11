# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_packet.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_sriov_packet.c`
- Purpose: serialization/deserialization of VF migration packets for PF-side save/restore streams.
- Important symbols: packet alloc/free/init, single-packet read/write helpers, descriptor/trailer initialization, and descriptor validation.
- Dependencies/integration: works with PF migration state, GT lookup, BO allocation for VRAM packets, and GuC KLV encoding for device descriptor metadata.
- Risks: packet protocol is strict. Header version must match, descriptor KLVs must fit exactly, and write/read APIs are partial and stateful across syscalls. VRAM packets allocate pinned BOs sized to payload.
- Study notes: descriptor currently validates only `devid` and `revid`; trailer is an empty end-of-stream marker.
