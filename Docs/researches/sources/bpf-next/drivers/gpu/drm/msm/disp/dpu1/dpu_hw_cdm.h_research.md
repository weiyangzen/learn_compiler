# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_cdm.h`
Defines the CDM configuration model: output dimensions/bit depth, horizontal and vertical downsample methods, target output type, bound pingpong, and the `dpu_hw_cdm_ops` interface. Integration is narrow but important for WB/HDMI paths that need chroma downsampling; study the enums because callers must translate format/topology decisions into these exact hardware-facing options.
