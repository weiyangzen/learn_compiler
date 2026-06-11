# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.h`
Declares the interface timing/status/config structs and the `dpu_hw_intf_ops` API used by encoders. The important configuration surface is `dpu_hw_intf_timing_params` plus tearcheck/autorefresh hooks; study it as the abstraction layer between DRM mode semantics and hardware timing/TE register programming.
