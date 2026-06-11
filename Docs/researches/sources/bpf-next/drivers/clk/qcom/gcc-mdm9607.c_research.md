# Research: sources/bpf-next/drivers/clk/qcom/gcc-mdm9607.c

Source group: `group-001135-fd89f5b754e1`
Grouped report: `Docs/researches/groups/group-001135-fd89f5b754e1_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-mdm9607.c`
Defines the GCC driver for `qcom,gcc-mdm9607`. This file builds a smaller Qualcomm clock tree centered on PLL roots (`gpll0`, `gpll1`, `gpll2`, `bimc_pll`), rate generators for BLSP, SDCC, USB, crypto, APSS/NoC/BIMC paths, then branch gates and reset lines exported through `gcc_mdm9607_clocks[]` and `gcc_mdm9607_resets[]`.

Important visible structure:
- Uses both alpha PLLs (`gpll0_early`, `gpll2_early`) and classic PLLs (`gpll1`, `bimc_pll`), with vote clocks (`gpll1_vote`, `bimc_pll_vote`) to model shared enable control.
- Parent maps are organized by available roots: XO-only, XO+GPLL0, XO+GPLL0+GPLL1+sleep, XO+GPLL0+BIMC, etc.
- Major peripheral families are BLSP QUP I2C/SPI/UART, SDCC1/2, USB HS/HSIC, crypto, GP clocks, and a few system fabric clocks.
- `pcnoc_bfdcd_clk_src` is flagged `CLK_IS_CRITICAL`; `bimc_ddr_clk_src` is `CLK_GET_RATE_NOCACHE`, indicating hardware-managed or frequently changing rate state.
- The probe path manually votes for GPLL0 (`regmap_update_bits(..., 0x45000, BIT(0), BIT(0))`) before `qcom_cc_really_probe()`; the comment says this is needed by `acpuclock`.

Dependencies and integration role:
- Depends on Qualcomm CC helpers plus `qcom,gcc-mdm9607.h` for exported clock/reset IDs.
- `qcom_cc_map()`/`qcom_cc_really_probe()` are used instead of the simpler `qcom_cc_probe()`, because the driver needs a pre-probe register write to force GPLL0 on.
- Exposes only clocks and resets in the visible code; no GDSC table is registered here.

Risks and study notes:
- Some vote bits are non-obvious, explicitly called out by comments, e.g. `gpll2_early` uses `BIT(3)` “apparently it's not 2”; these SoC-specific quirks are likely failure points during porting.
- Many BLSP definitions differ only by register offset, so indexing mistakes in source/branch/reset tables are the main maintenance hazard.
- `gcc_apss_tcu_clk` is backed by `bimc_ddr_clk_src` in the branch definition, while a separate `apss_tcu_clk_src` also exists; that asymmetry is worth checking first if APSS TCU clock behavior looks wrong.
- Good study path: compare how a simple peripheral clock is built (`blsp1_qup1_i2c_apps_clk_src` + branch) versus a more special-case clock (`gpll1` + `gpll1_vote` + parent maps).
