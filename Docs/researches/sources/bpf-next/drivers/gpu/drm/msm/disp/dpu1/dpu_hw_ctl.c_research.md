# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_ctl.c`
Implements CTL-path register programming: pending flush bookkeeping, trigger/start/reset control, blendstage mapping, active block programming, and two generations of interface-config and flush semantics. The highest-value symbols are the `update_pending_flush_*` family, `trigger_flush[_v1]`, `setup_blendstage()`, `reset_intf_cfg_v1()`, and init-time ops selection based on `core_major_ver`; risks are numerous magic bit positions, divergent pre/post-5.0 register models, and the fact that pending masks are software-cached state that must stay synchronized with hardware and higher-level commit ordering.
