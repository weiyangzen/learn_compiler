# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt6765-vcodec.c

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt6765-vcodec.c`
MT6765 VCODEC leaf provider with inverse gates for larb, VENC, JPGENC, and VDEC under one register bank. It is simple descriptor-driven code, but the naming (`SET0/SET1/SET2/SET3`) suggests one register bank is fronting multiple functional engines, so gate sequencing can matter in codec bring-up.
