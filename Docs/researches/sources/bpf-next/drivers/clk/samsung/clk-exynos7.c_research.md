# Research: sources/bpf-next/drivers/clk/samsung/clk-exynos7.c

Source group: `group-001175-91dbd196caa5`
Grouped report: `Docs/researches/groups/group-001175-91dbd196caa5_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-exynos7.c`
- Purpose: declarative Common Clock Framework description for many Exynos7 CMU domains (`TOPC`, `TOP0`, `TOP1`, `CCORE`, `PERIC0`, `PERIC1`, `PERIS`, `FSYS0`, `FSYS1`, `MSCL`, `AUD`). The file is almost entirely clock topology data: register offsets plus `samsung_*_clock` tables collected into `samsung_cmu_info`.
- Important symbols/config: each domain defines register-offset macros, parent-name arrays via `PNAME(...)`, then mux/div/gate/fixed-factor/fixed-rate/PLL tables. Registration is per-domain through `samsung_cmu_register_one()` inside `exynos7_clk_*_init()` and bound with `CLK_OF_DECLARE(...)`, so these CMUs come up from DT compatible strings rather than a platform driver.
- Dependencies: `linux/clk-provider.h`, local `clk.h` helper macros (`MUX`, `DIV`, `GATE`, `PLL`, `FFACTOR`, `FRATE`), and `dt-bindings/clock/exynos7-clk.h` for exported clock IDs like `TOPC_NR_CLK`, `ACLK_*`, `SCLK_*`, `DOUT_*`.
- Integration role: `TOPC` is the root clock source block here, defining PLLs and distributing `sclk_*` / `aclk_*` outputs consumed by later domains. `TOP0` and `TOP1` reshape those into PERIC/FSYS-facing clocks. Peripheral CMUs mostly select between `fin_pll` fallback and top-level generated clocks, then gate clocks for individual IP blocks.
- Risks: cross-domain coupling is entirely by string parent names, so rename/order mistakes are easy to introduce and hard to detect. Several clocks are marked `CLK_IS_CRITICAL`, notably `aclk_ccore_133` and `aclk_fsys1_200`; disabling them would break register access or core fabric. PHY/audio inputs are modeled as fixed-rate or direct external parents, so board-specific mismatches would surface as bad derived rates. Only the audio PLL has an explicit rate table in this excerpt, which limits visible programmability.
- Study notes: read each domain as a pipeline: PLL/fixed-rate source -> mux -> optional divider -> gate. `TOPC`/`TOP0`/`TOP1` are the key sources to understand first; the later blocks are mostly consumers. The comment above `CLK_ACLK_FSYS1_200` is a practical clue that some gates exist only to preserve CMU accessibility until runtime PM is implemented.
