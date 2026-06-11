# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push.h`
Core NVIF pushbuffer builder interface. `struct nvif_push` carries writable buffer pointers plus `wait`/`kick` callbacks and HW tracking; `PUSH_WAIT()` reserves space, `PUSH_KICK()` flushes pending words, and the many `PUSH_*` macros encode method/data sequences with compile-time address-stride assertions. Dependencies are `nvif_mem`, debug printing, and `nvhw/drf.h`; this is the base abstraction consumed by class-specific `push*.h` headers. Main risks are macro density, side-effect sensitivity in arguments, and silent ABI breakage if method spacing or reservation accounting is wrong.
