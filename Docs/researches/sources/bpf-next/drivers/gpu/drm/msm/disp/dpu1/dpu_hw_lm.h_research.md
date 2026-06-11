# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.h

Source group: `group-001715-2d717f0e4e8d`
Grouped report: `Docs/researches/groups/group-001715-2d717f0e4e8d_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.h`
- Purpose: public LM interface and state container definitions.
- Important symbols: `struct dpu_hw_mixer_cfg` carries output geometry and right-mixer split flag; `struct dpu_hw_lm_ops` exposes mixer-out, blend, alpha-out, blendstage, border color, and MISR hooks; `struct dpu_hw_mixer` stores register map, catalog pointers, ops, and cached config.
- Dependencies: imports shared hardware types from `dpu_hw_mdss.h` and `dpu_hw_util.h`; forward-declares `dpu_hw_stage_cfg`.
- Integration role: common contract between low-level LM implementation and the rest of DPU composition code.
- Risks/study notes: ops are version-optional by design, so callers must tolerate NULL entries for unsupported functions like blendstage clearing on older cores.
