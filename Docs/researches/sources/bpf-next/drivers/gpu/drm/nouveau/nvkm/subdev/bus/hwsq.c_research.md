# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.c

Source group: `group-001746-78524ac5f733`
Grouped report: `Docs/researches/groups/group-001746-78524ac5f733_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.c`
Purpose: implements construction and encoding of hardware sequencer microcode blobs. Important symbols: `struct nvkm_hwsq`, `nvkm_hwsq_init/fini`, `nvkm_hwsq_wr32/setf/wait/wait_vblank/nsec`, and internal `hwsq_cmd()`. Dependencies/integration: final execution is delegated to `bus->func->hwsq_exec`; used by higher-level memory/clock code to batch register programming. Risks/study: encoded command stream size must fit backend `hwsq_size`; `wait_vblank` uses a heuristic on active heads and may do nothing if no head is active.
