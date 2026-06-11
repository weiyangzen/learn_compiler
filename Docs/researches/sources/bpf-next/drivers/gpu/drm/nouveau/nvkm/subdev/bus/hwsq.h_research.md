# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.h

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.h`
Purpose: inline convenience layer wrapping `nvkm_hwsq` for call sites. Important symbols/config: `struct hwsq`, `struct hwsq_reg`, helpers `hwsq_reg*()`, `hwsq_init/exec/rd32/wr32/mask/setf/wait/...`; `sequence` caching avoids rereading registers within one build session. Dependencies/integration: thin API used by bus clients to compose HWSQ programs without knowing bytecode. Risks/study: stale cached `reg->data` is only invalidated by `sequence`, so reuse across sessions must respect `hwsq_init()`.
