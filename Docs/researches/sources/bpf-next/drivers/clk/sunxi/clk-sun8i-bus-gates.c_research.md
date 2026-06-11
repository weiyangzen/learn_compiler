# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun8i-bus-gates.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun8i-bus-gates.c`
Creates a sparse onecell provider for H3/A83T bus gates, choosing each gate’s parent dynamically from the numeric `clock-indices` range (`AHB1`, `AHB2`, `APB1`, `APB2`). It depends on DT `clock-names`, `clock-indices`, and `clock-output-names`, uses one shared `gates_lock`, and registers each gate with `clk_register_gate()` against the computed register word/bit. Visible risks: early `return` paths inside parent lookup leak the mapped register, and `clk_num` is derived from the last `clock-indices` element rather than the actual max, so correctness assumes sorted DT indices.
