# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/base.c

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvdec/base.c`
Purpose/integration: generic NVDEC engine constructor layered over `nvkm_engine` plus `nvkm_falcon`. Important symbols: `nvkm_nvdec_dtor`, static `nvkm_nvdec` engine func, and `nvkm_nvdec_new_()` which allocates the engine, loads a firmware interface via `nvkm_firmware_load()`, stores `nvdec->func`, and constructs the falcon at caller-provided `addr`. Dependencies: `priv.h`, `core/firmware.h`, and the falcon framework. Risks/study notes: firmware loading is a hard gate here (`-ENODEV` on failure), so availability/configuration matter as much as code.
