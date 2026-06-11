# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_catalog.h`
Declares the catalog ABI used across the DPU driver: feature enums, block-info structs, per-block capability/config structs, performance/QoS/CDP/VBIF descriptors, and the top-level `struct dpu_mdss_cfg`. This header is the schema that ties catalog data to runtime hardware objects; study the many feature-bit enums and flush/format/perf-related structs because nearly every other file branches on `mdss_ver`, block features, or catalog-provided function data.
