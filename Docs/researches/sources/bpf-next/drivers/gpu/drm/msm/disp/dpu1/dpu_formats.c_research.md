# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.c`
Provides framebuffer layout derivation for linear and UBWC/tiled formats by computing per-plane pitches, sizes, total size, and DMA/IOMMU addresses from `drm_framebuffer` plus `msm_format`. The critical logic is `_dpu_get_v_h_subsample_rate()`, UBWC-specific tile/meta math, linear subsampling validation, and address remapping for UBWC YUV/RGB layouts; risks are strict width/height divisibility checks, pitch validation against user-provided pitches, and subtle format-specific plane ordering.
