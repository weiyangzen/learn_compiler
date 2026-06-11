# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fifo.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fifo.h`
- Purpose: extracted FIFO/channel-allocation and RC-notification ABI for 570 RM.
- Important symbols/config: `NV_CHANNEL_ALLOC_PARAMS`, `NV_MEMORY_DESC_PARAMS`, many `NVOS04_FLAGS_*`, `ErrorNotifierType`, `rpc_rc_triggered_v17_02`, and constructed-falcon query structs.
- Dependencies: `nvrm/nvtypes.h`, engine type constants from other headers at use sites.
- Integration role: backing ABI for RM channel creation, notifier memory description, RC-triggered notifications, and internal FIFO controls.
- Risks: many fields are marked reserved/ignored but still part of the fixed binary layout; flag bit definitions are dense and easy to misuse.
- Study notes: the channel ABI exposes secure-channel IV/HMAC fields, which indicates the same layout must serve both ordinary and confidential-compute paths.
