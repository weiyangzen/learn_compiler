# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/user.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/user.h`
Declares the NVIF “user” object wrapper. `struct nvif_user` embeds `nvif_object` and dispatches through `nvif_user_func` (`doorbell`, `time`); constructor/destructor APIs act on `nvif_device`, and `nvif_userc361` is an exported backend. Integration role is a tiny abstraction for per-device user services; implementation details are intentionally elsewhere.
