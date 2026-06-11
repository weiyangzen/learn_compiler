# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/bar.h

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/bar.h`
- Purpose: RM ABI for BAR PDE updates.
- Important symbols: `NV_RPC_UPDATE_PDE_BAR_TYPE`, `UpdateBarPde_v15_00`, `rpc_update_bar_pde_v15_00`.
- Dependencies: `nvrm/nvtypes.h`.
- Integration role: consumed by BAR/page-table management code outside this prompt; r535 `gsp.c` stores RM BAR PDE bases that likely pair with this RPC.
- Risks: enum values are protocol-visible; the 64-bit aligned fields must match firmware expectations.
- Study notes: narrow header, but binary-tooling relevant because BAR1/BAR2 PDE sync is central to GSP-managed VM.
