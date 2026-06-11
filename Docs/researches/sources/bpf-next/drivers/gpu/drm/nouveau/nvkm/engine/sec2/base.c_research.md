# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/base.c

Source group: `group-001745-55e05c16666f`
Grouped report: `Docs/researches/groups/group-001745-55e05c16666f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/sec2/base.c`
Generic SEC2 engine lifecycle: `nvkm_sec2_new_()` allocates the engine, loads a firmware interface (`nvkm_firmware_load`), constructs the falcon plus queue manager/command/message queues, and `nvkm_sec2_init/fini` handle falcon acquisition, start, unload command, interrupt gating, and queue teardown. Dependencies are the falcon queue stack, firmware selector, MC interrupt framework, and generation-specific `nvkm_sec2_func`; risks are timeout-heavy shutdown/start paths and correct `initmsg` state transitions being essential for queue setup.
