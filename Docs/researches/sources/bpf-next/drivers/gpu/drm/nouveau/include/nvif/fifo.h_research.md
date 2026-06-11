# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/fifo.h

Source group: `group-001732-a016d96de849`
Grouped report: `Docs/researches/groups/group-001732-a016d96de849_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/fifo.h`
Contains runlist-selection helpers, especially `nvif_fifo_runlist_ce()` which derives copy-engine-capable runlists while excluding GRCE-only overlap unless necessary. It depends on `device.h` and `NV_DEVICE_HOST_RUNLIST_ENGINES_*` masks; the study point is the specific fallback rule when CE-only runlists do not exist.
