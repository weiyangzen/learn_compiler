# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_offset.h

Source group: `group-001506-9cf9551ea9ce`
Grouped report: `Docs/researches/groups/group-001506-9cf9551ea9ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_offset.h`
- Purpose: register offset table for MP 15.0.0, covering SMN message windows, scratch registers, interrupt plumbing, public firmware flags, and an additional ASP public PCRU block.
- Important symbols/configuration: MP1 SMN remains broad (`C2PMSG_0` through `_127`, `IH_*`, `FPS_CNT`, `EXT_SCRATCH0` through `_31`) at base index `1`; MPASP SMN is reduced to selected message IDs plus `IH_*` at base index `0`; new `regMPASP_PCRU1_MPASP_C2PMSG_64` through `_71` live in `mp_SmuMpASPPub_PcruDec` at base address `0x3800000`, base index `3`; `regMP1_CRU1_MP1_FIRMWARE_FLAGS` now uses base index `5`.
- Dependencies: pairs with the 15.0.0 mask header and the driver’s register access layer; comments document separate address spaces rather than behavior.
- Integration role: this file expresses the hardware routing changes for 15.0.0, especially the split between ASP SMN space and ASP public PCRU space.
- Risks: the base-index change for firmware flags (`7` in 14.0.2 visible data, `5` here) is the kind of generation-specific detail that would break accesses if abstracted poorly; similarly, ASP registers now span multiple blocks and could be confused.
- Study notes: key deltas versus 14.0.2 are the disappearance of visible `MP1_SMN_PUB_CTRL`, the tighter ASP SMN subset, and the addition of PCRU-based ASP message registers, which likely reflects an interface relocation on newer ASICs.
