# Research: sources/bpf-next/drivers/clk/mediatek/clk-mt8188-imp_iic_wrap.c

Source group: `group-001110-1d8b29bdfe91`
Grouped report: `Docs/researches/groups/group-001110-1d8b29bdfe91_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-mt8188-imp_iic_wrap.c`
Purpose: gates I2C wrapper instances for three MT8188 regions. Important symbols: `imp_iic_wrap_cg_regs` with reversed set/clr offsets (`set=0xe08`, `clr=0xe04`), `GATE_IMP_IIC_WRAP`, and `CLK_OPS_PARENT_ENABLE` flag. Dependencies/integration: DT compatibles for `-c/-w/-en`, parent `top_i2c`, simple probe/remove. Risks/study notes: parent-enable semantics matter for functional I2C; the unusual set/clr ordering is an easy hardware-description mistake point.
