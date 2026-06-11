# Research: sources/bpf-next/drivers/gpu/drm/arm/malidp_regs.h

Source group: `group-001611-7827dee3f1a2`
Grouped report: `Docs/researches/groups/group-001611-7827dee3f1a2_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/malidp_regs.h`
Register and bitfield definitions for Mali-DP500/550/650 DE/SE/DC blocks, IRQs, scaling engine, memwrite, MMU prefetch, AFBC decoder, and address-space layouts. It is the low-level ABI map the whole Mali-DP driver programs against. Study note: this file encodes major product differences; reading it alongside `malidp_hw.c` is the shortest path to understanding variant handling.
