# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/device.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/device.h`
Defines `nvif_device`, bundling an `nvif_object`, cached `nv_device_info_v0`, runlist metadata array, and `nvif_user` mapping helper, plus ctor/map/time APIs. It depends on `cl0080.h` and `user.h`, integrates as the gateway from client to hardware capabilities, and risks include stale cached info or partial initialization of runlist arrays.
