# Research: sources/bpf-next/drivers/media/platform/qcom/venus/venc.h

Source group: `group-002201-84d0a45812c1`
Grouped report: `Docs/researches/groups/group-002201-84d0a45812c1_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/venc.h`
- Purpose: minimal encoder-local header.
- Important symbol: `int venc_ctrl_init(struct venus_inst *inst);`
- Integration role: lets `venc.c` initialize the encoder control handler while keeping control implementation in `venc_ctrls.c`.
- Study note: no structs or constants live here; the actual encoder data model is elsewhere (`core.h` / helper headers).
