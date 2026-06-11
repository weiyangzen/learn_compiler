# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/client.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/client.c`
- Purpose: r570 RM root-client constructor.
- Important symbols: `r570_gsp_client_ctor`, `r570_client`.
- Dependencies: `rm/rm.h`, `nvrm/client.h`, RM alloc helpers.
- Integration role: supplies the `.client` API hook for r570 object-tree construction.
- Risks: only sets `processID = ~0`; `processName` and other identification remain unset.
- Study notes: the constructor uses the client object both as parent and output object, reflecting root allocation semantics.
