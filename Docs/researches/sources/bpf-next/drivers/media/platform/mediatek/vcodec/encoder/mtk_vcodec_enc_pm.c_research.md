# Research: sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.c

Source group: `group-002190-b1e9a0ec6931`
Grouped report: `Docs/researches/groups/group-002190-b1e9a0ec6931_research.md`

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.c`
- Purpose: encoder power/clock management helpers.
- Important symbols/configuration: `mtk_vcodec_init_enc_clk()` parses `clock-names` from DT and acquires clock handles; `mtk_vcodec_enc_pw_on/off()` wrap runtime PM; `mtk_vcodec_enc_clock_on/off()` enable/disable all encoder clocks in order.
- Dependencies: common PM struct `mtk_vcodec_pm`, Linux clk and runtime PM APIs.
- Integration role: called by probe for clock discovery and around each encode operation by `venc_if_encode()`.
- Risks: partial clock-enable failures roll back previously enabled clocks; callers must pair power and clock transitions correctly.
- Study notes: clock topology is DT-driven rather than hardcoded.
