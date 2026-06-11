# Research: sources/bpf-next/drivers/gpu/drm/Kconfig

Source group: `group-001317-93165e496d8c`
Grouped report: `Docs/researches/groups/group-001317-93165e496d8c_research.md`

## `sources/bpf-next/drivers/gpu/drm/Kconfig`
Primary DRM subsystem configuration menu: it defines `DRM` and a large set of helpers/features such as KMS, panic rendering, RAS, clients, TTM, exec/GPUVM/GPUSVM, DRM-side buddy/suballoc helpers, fbdev-related helpers, and then sources all driver Kconfigs. Important configuration edges include broad `select` usage (`DMA_SHARED_BUFFER`, `SYNC_FILE`, `KCMP`, display helpers, etc.), `DRM_BUDDY` selecting `GPU_BUDDY`, and panic/QR/debug options layered under `DRM_PANIC`. Integration role is feature topology for the whole DRM tree; risks are config coupling, hidden helper enablement via `select`, and the size/complexity of the driver menu. Study note: map which options are subsystem helpers versus actual device drivers before chasing code.
