# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/subdev.c

Source group: `group-001737-3f28b60cd4b2`
Grouped report: `Docs/researches/groups/group-001737-3f28b60cd4b2_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/subdev.c`
- Purpose: common subdevice framework covering naming, debug-level selection, one-time init, runtime refcounted init/fini, destruction, and interrupt/info dispatch.
- Important symbols: `nvkm_subdev_type[]` is generated from `core/layout.h`; `nvkm_subdev_init_()` enforces `oneinit` then `init`; `nvkm_subdev_ref()/unref()` gate subdevice enablement with a refcount and mutex; `nvkm_subdev_fini()` resets hardware through `nvkm_mc_reset()` after optional driver-specific fini; `__nvkm_subdev_ctor()` assigns identity and initial user count.
- Dependencies/integration: tied to `nvkm_device`, `nvkm_mc_reset`, option parsing for per-subdev debug levels, and layout metadata. All engines and non-engine subdevices are built on this state machine.
- Risks/study notes: refcount semantics are subtle because ctor seeds `refcount = 1`, while `nvkm_subdev_init()` skips work if the count is zero. Error paths in `nvkm_subdev_ref()` intentionally initialize under the mutex before publishing a live refcount.
