# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_formats.h`
Small public header exposing `dpu_find_format()`, `dpu_format_populate_addrs()`, and `dpu_format_populate_plane_sizes()` for other DPU blocks. Its main study value is that format validation is a simple linear scan over catalog-provided DRM fourcc arrays, so supported-format policy lives in catalog/config rather than here.
