# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ifc00d.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/ifc00d.h`
GP100 VMM extension swaps in `fault_replay` at create time and adds extra VMM methods for fault replay/cancel with a small cancel payload. It integrates with Pascal fault-handling features, and risks are operational: wrong fault identifiers or misuse of replay/cancel flows could destabilize recovery.
