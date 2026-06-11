# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/rpcfn.h

Source group: `group-001751-28df9afc0b35`
Grouped report: `Docs/researches/groups/group-001751-28df9afc0b35_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/rpcfn.h`
- Purpose: enumerates RM/GSP/UVM RPC function IDs used over the GSP message queue.
- Important symbols/config: `NV_VGPU_MSG_FUNCTION_*` from `NOP` through `NUM_FUNCTIONS`; notable IDs used in visible code include `GET_GSP_STATIC_INFO` and `GSP_SET_SYSTEM_INFO`.
- Dependencies: `nvrm/nvtypes.h`; macro-generated enum pattern mirrors `msgfn.h`.
- Integration role: numeric RPC function namespace shared between host driver and firmware.
- Risks: very broad ABI surface with deprecated holes and reserved slots; callers must use exact numeric IDs expected by the loaded firmware version.
- Study notes: the split between `RM`, `GSP`, and `UVM` prefixes is semantic only; all live in one flat enum.
