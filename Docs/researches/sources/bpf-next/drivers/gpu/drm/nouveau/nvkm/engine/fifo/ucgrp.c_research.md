# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/ucgrp.c

Source group: `group-001740-e700e2c52311`
Grouped report: `Docs/researches/groups/group-001740-e700e2c52311_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/ucgrp.c`
User-facing channel-group object wrapper. It exposes only group-supported channel classes in `nvkm_ucgrp_sclass()`, allocates groups via `nvkm_cgrp_new()` in `nvkm_ucgrp_new()`, and returns the allocated `cgid` to userspace through `nvif_cgrp_args`. Integration role: bridge between NVIF object creation and internal `nvkm_cgrp` lifetime. Risk/study note: creation is strictly versioned (`v0`) and depends on an existing runlist plus a valid VMM handle.
