# Research: sources/bpf-next/drivers/clk/uniphier/clk-uniphier-cpugear.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/uniphier/clk-uniphier-cpugear.c`
Purpose: UniPhier CPU gear clock, implemented as a mux with handshake/update semantics. Important registers are `STAT`, `SET`, and `UPD`; `set_parent` writes the new selection, triggers `UNIPHIER_CLK_CPUGEAR_UPD_BIT`, then polls until hardware clears it. Integration role: `clk-uniphier-core.c` instantiates this for SoC CPU clock-selection entries described in `clk-uniphier-sys.c`. Dependencies are `regmap` and generic CCF mux-style rate determination. Risks/study notes: `get_parent()` returns `-EINVAL` cast to `u8` on invalid state, matching common CCF style but still easy to mishandle mentally; parent indices are limited by the provided mask and static parent-name order, so data-table correctness is critical.
