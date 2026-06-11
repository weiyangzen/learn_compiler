# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_internal.h

Source group: `group-002394-7bc895729dee`
Grouped report: `Docs/researches/groups/group-002394-7bc895729dee_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/hw_atl2/hw_atl2_internal.h`
Purpose/symbols: ATL2 private constants and encodings: MTU/ring limits, interrupt IDs, RSS/TC sizes, ART tag offsets/masks, action encoding macros, RSS hash-type enum, and `struct hw_atl2_priv`.
Dependencies/integration: Shared by ATL2 core, firmware, and LLH layers to keep register programming and ART semantics consistent.
Risks/study notes: This file is effectively part of the hardware ABI; the tag offsets and `HW_ATL2_ACTION(...)` packing must stay aligned with firmware/hardware expectations, and `art_base_index` in `hw_atl2_priv` is central to all new-RPF filter placement.
