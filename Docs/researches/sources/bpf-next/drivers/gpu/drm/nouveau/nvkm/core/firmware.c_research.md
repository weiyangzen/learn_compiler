# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/firmware.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/firmware.c`
Purpose: loads firmware blobs, wraps them as NVKM memory, and supports RAM/DMA/SGT-backed firmware images. Important symbols: `nvkm_firmware_get/put`, `nvkm_firmware_load_name/blob`, `nvkm_firmware_ctor/dtor`, and `nvkm_firmware_mem_*` methods. Dependencies/integration: used by subdevices needing official `nvidia/<chip>/...bin` firmware, and can map firmware memory into GPU VMMs. Risks/study notes: memory backing mode changes coherency and mapping behavior; teardown must mirror allocation type exactly.
