# Research: sources/bpf-next/drivers/clk/visconti/reset.c

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/visconti/reset.c`
Generic reset-controller implementation for Visconti SoCs. It asserts/deasserts/reset lines by regmap bit updates on `rson_offset`/`rsoff_offset`, wraps them in `reset_control_ops`, and registers a devm reset controller bound to the device’s DT node. Risks/study notes: `status()` likely has a bug because it returns `!(reg & data->rs_idx)` instead of testing `BIT(data->rs_idx)`, so status interpretation is probably wrong except for `rs_idx == 0`.
