# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_drv.h

Source group: `group-001735-97a72d979e54`
Grouped report: `Docs/researches/groups/group-001735-97a72d979e54_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nouveau_drv.h`
Primary shared Nouveau DRM header. It defines driver version metadata, core structs (`nouveau_drm`, `nouveau_cli`, `nouveau_cli_work`), logging macros, utility helpers, and selected inline accessors for clients, UVMM/VMM, and NVKM subdevices.

`struct nouveau_drm` is the key integration map: it aggregates NVIF/NVKM handles, TTM/GEM state, fence/channel state, display, PM helpers, SVM/DMEM, hwmon, LED, and audio component registration. `struct nouveau_cli` encapsulates per-open-file client state, including device/MMU/VMM ownership and async deferred work tied to fences.

Dependencies include DRM, TTM, NVIF, Nouveau internal headers, and direct NVKM subdevice accessors. The file also documents ABI version history and warns that raw NVKM accessors (`nvxx_*`) are legacy escape hatches, especially problematic under GSP-RM.

Study notes: this header is the best high-level map for subsystem coupling. Locking boundaries are visible here (`clients_lock`, `client_mutex`, `audio.lock`, tile spinlock), which helps interpret concurrency in implementation files.
