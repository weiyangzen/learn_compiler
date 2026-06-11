# Research: sources/bpf-next/drivers/bus/mhi/common.h

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/common.h`
- Purpose: shared protocol/header definitions for both MHI host and endpoint implementations: register offsets, field masks, TRE/event constructors, context layouts, and state/packet enums.
- Important symbols: register constants (`MHICTRL`, `BHIE_*`), TRE macros (`MHI_TRE_CMD_*`, `MHI_TRE_EV_*`, `MHI_TRE_DATA_*`), context structs (`mhi_event_ctxt`, `mhi_chan_ctxt`, `mhi_cmd_ctxt`, `mhi_ring_element`), enums for packet types and event completion codes.
- Dependencies/integration: this is the binary/protocol contract layer consumed by both `mhi/host/*` and `mhi/ep/*`.
- Risks/study notes: this file is ABI-critical. Many helpers encode/decode specific bit positions and little-endian formats; any divergence between host and endpoint use would corrupt ring interpretation. `mhi_state_str()` is generated from macro lists and is reused across debug/state handling.
