# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100.h

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100.h`
A100 main CCU numbering header. It imports dt-binding clock/reset headers, assigns exported indices for root and derived PLL clocks, CPU and bus clocks, notes which clocks are exported elsewhere or intentionally omitted, and defines `CLK_NUMBER` from `CLK_CSI_ISP + 1`.

Its integration role is stable ABI numbering for the large `sun50i_a100_hw_clks` table. The noteworthy aspect is the deliberate sparsity: comments mark clocks exported for PRCM or PIO and explain why some obvious internal clocks do not get local IDs. Risk is ABI fragility if new exported clocks are inserted without preserving existing numbering. Study note: read this header alongside the onecell table, not in isolation.
