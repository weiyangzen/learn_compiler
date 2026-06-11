# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.c

Source group: `group-001739-c9f78fd59f64`
Grouped report: `Docs/researches/groups/group-001739-c9f78fd59f64_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/fifo/cgrp.c`
Implements channel groups (`nvkm_cgrp`) and shared per-engine/per-address-space context lifetimes via `nvkm_ectx`, `nvkm_vctx`, and refcounted getters/putters. It creates engine objects lazily, allocates/binds subcontexts on demand, tracks VMM engine references for MMU invalidation, and manages group IDs when hardware channel groups exist. Dependencies include `chan`, `chid`, `runl`, GPU object and VMM support. Risks are concurrency and lifetime heavy: refcounts, list membership, and cross-links between group, engine, channel, and VMM must stay consistent.
