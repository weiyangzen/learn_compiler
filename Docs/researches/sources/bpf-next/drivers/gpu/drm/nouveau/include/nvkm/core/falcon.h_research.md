# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/falcon.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvkm/core/falcon.h`
High-level Falcon microcontroller support and firmware boot plumbing. It defines Falcon memory types, PIO/DMA transfer function tables, generic load/reset helpers, logging macros, `nvkm_falcon_fw` firmware state, queue-manager/message abstractions, and many chipset-specific helpers/exported implementations. Dependencies include `core/firmware.h` and engine-side Falcon definitions; integration role is the shared control plane for PMU/SEC2/NVDEC/NVENC/GSP/FSP-class engines. Risks are substantial: firmware layout fields are ABI-like, load/boot ordering is delicate, and queue/message structs underpin cross-CPU protocol correctness.
