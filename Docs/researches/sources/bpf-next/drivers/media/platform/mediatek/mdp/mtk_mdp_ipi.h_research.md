# Research: sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_ipi.h

Source group: `group-002187-b9d8fb8595f4`
Grouped report: `Docs/researches/groups/group-002187-b9d8fb8595f4_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/mdp/mtk_mdp_ipi.h`
- Purpose: packed AP<->VPU message and shared-memory layout for legacy MDP offload.
- Important symbols: message ids (`AP_MDP_*`, `VPU_MDP_*`), IPI structs for init/process/deinit, `struct mdp_process_vsi` containing src/dst config, buffers, and misc transform fields.
- Dependencies: fixed-width integer types and `#pragma pack(push, 4)` ABI constraints.
- Integration role: firmware ABI consumed by `mtk_mdp_vpu.c` and register-population code.
- Risks: ABI is hard-coded and versionless in this file; field-size/layout drift would break firmware communication.
- Study notes: source/destination config carries crop and stride info, while actual plane addresses live in `mdp_buffer`.
