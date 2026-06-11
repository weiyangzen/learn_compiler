# Research: sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_catalog.c

Source group: `group-001708-087b062aec4f`
Grouped report: `Docs/researches/groups/group-001708-087b062aec4f_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/adreno/a2xx_catalog.c`
Purpose: static catalog of supported Adreno 2xx GPUs for the MSM driver. Important symbols: `a2xx_gpus[]` entries mapping chip IDs to family/revision, firmware names, GMEM size, inactive period, and shared `a2xx_gpu_funcs`, plus `DECLARE_ADRENO_GPULIST(a2xx)`. Dependencies/integration: consumed by Adreno probe/catalog lookup logic elsewhere to identify hardware and load matching firmware. Risks/study notes: firmware filenames and GMEM sizes are ABI-relevant; support is strictly table-driven, so missing chip IDs or wrong revisions would block bring-up.
