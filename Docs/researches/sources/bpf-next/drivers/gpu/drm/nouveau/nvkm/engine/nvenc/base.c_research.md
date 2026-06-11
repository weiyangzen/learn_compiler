# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/base.c

Source group: `group-001744-8730e7eaa366`
Grouped report: `Docs/researches/groups/group-001744-8730e7eaa366_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/nvenc/base.c`
Purpose/integration: generic NVENC engine constructor, paralleling NVDEC but without an address parameter. Important symbols: `nvkm_nvenc_dtor`, static `nvkm_nvenc` engine func, and `nvkm_nvenc_new_()` which allocates the engine, loads firmware interface data, stores `nvenc->func`, and constructs the falcon with address `0`. Dependencies: `priv.h`, `core/firmware.h`, falcon framework. Risks/study notes: again, firmware loading is the main creation gate; the visible engine func exposes no classes itself.
