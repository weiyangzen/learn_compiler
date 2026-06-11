# Research: sources/bpf-next/drivers/media/platform/qcom/venus/vdec.h

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/vdec.h`
- Purpose: tiny decoder header exposing control initialization.
- Important symbols: `vdec_ctrl_init(struct venus_inst *inst)`.
- Dependencies: forward-declares `struct venus_inst`.
- Integration role: lets `vdec.c` initialize per-instance V4L2 decoder controls from `vdec_ctrls.c`.
- Risks and study notes: no standalone logic here.
