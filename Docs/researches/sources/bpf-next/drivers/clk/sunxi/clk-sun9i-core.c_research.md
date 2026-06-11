# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun9i-core.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun9i-core.c`
Collects several A80 core clock definitions implemented via the generic factors framework: PLL4, GT, AHB, APB0, and APB1, each with its own factor getter, field layout, spinlock, and `CLK_OF_DECLARE` setup. The file’s main pattern is “SoC-specific rate formula + `clk_factors_config` + `sunxi_factors_register()`”; GT is critical, others are normal providers. Visible risks worth studying: `sun9i_a80_get_gt_factors()` stores `req->m = div` even though the comment formula uses `(m + 1)`, and `sun9i_a80_get_apb1_factors()` computes `req->m = (req->parent_rate >> req->p) - 1`, which looks inconsistent with the 5-bit `mwidth` and the stated divider formula.
