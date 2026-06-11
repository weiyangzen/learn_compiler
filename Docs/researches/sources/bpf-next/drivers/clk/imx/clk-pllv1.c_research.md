# Research: sources/bpf-next/drivers/clk/imx/clk-pllv1.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-pllv1.c`
- Purpose: legacy PLLv1 read-only rate calculator for older i.MX generations.
- Important symbols: `clk_pllv1`, helpers `is_imx1_pllv1()`/`is_imx21_pllv1()`/`is_imx27_pllv1()`, sign handling for `mfn`, and `imx_clk_hw_pllv1()`.
- Dependencies: `clk.h`, CCF, a single packed PLL register format with `mfi/mfn/mfd/pd`.
- Integration role: provides only `recalc_rate`; no prepare/set-rate path is implemented.
- Risks/study notes: sign interpretation for `mfn` varies by SoC type and is easy to get wrong; macro `to_clk_pllv1` uses `container_of(..., clk)` while struct member is `hw`, which is a visible code smell worth checking against build context/macros.
