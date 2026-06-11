# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/firmware.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/firmware.h`
Firmware image wrapper and firmware-selection macro. `struct nvkm_firmware` abstracts firmware storage type (RAM/DMA/SGT), host image bytes, physical address, and backing `nvkm_memory`; helper APIs load blobs/named firmware. `nvkm_firmware_load()` is the most important symbol: it interprets device options like `Nv<name>Fw` and `Nv<name>FwVer`, picks a loader entry, and returns either the chosen interface or `ERR_PTR`. Integration role is common firmware policy; risk is that option parsing affects runtime firmware path/version selection globally.
