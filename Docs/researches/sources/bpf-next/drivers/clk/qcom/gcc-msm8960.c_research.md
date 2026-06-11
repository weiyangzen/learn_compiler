# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8960.c

Source group: `group-001139-391053e2c3cf`
Grouped report: `Docs/researches/groups/group-001139-391053e2c3cf_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8960.c`
**Purpose:** Qualcomm GCC driver for `qcom,gcc-msm8960` and `qcom,gcc-apq8064`. It declares the SoC clock tree, vote gates, branch clocks, HFPLLs, and reset lines, then registers them through `qcom_cc_probe()`.

**Important symbols/configuration:** `pll3`, `pll8`, `pll14` and their `*_vote` wrappers model shared PLL control; `hfpll0/1/2/3/hfpll_l2` model CPU/L2 PLLs with SoC-specific register layouts in `hfpll*_data`. The file is mostly large static clock descriptions: `clk_rcg` sources with `freq_tbl` rate tables, `clk_branch` gates for UART/QUP/SDC/USB/SATA/PCIe/etc, and clock/reset index tables `gcc_msm8960_clks`, `gcc_apq8064_clks`, `gcc_msm8960_resets`, `gcc_apq8064_resets`. `regmap_config` limits differ by SoC (`0x3660` vs `0x3880`), and `of_device_id` selects `qcom_cc_desc`.

**Dependencies/integration role:** Relies on the common Qualcomm clock stack (`common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-hfpll.h`, `reset.h`) plus DT binding enums from `dt-bindings/clock` and `dt-bindings/reset`. Probe registers fixed board clocks (`cxo` 19.2 MHz, `pxo` 27 MHz), exposes clocks/resets to consumers via the Common Clock Framework, and also either populates child DT nodes or creates a fallback `qcom-tsens` platform device.

**Risks:** The APQ8064 HFPLL register override happens after `qcom_cc_probe()`, so `hfpll1`/`hfpll_l2` may be registered with the wrong `hfpll_data` if registration snapshots state during probe. The file is heavily table-driven and repetitive, so index/offset/bit mismatches are easy to introduce and hard to audit. Static global clock objects are mutated at runtime, which is fragile if reused across variants.

**Study notes:** Read this as a hardware register map encoded into C structs. The key pattern is `source rcg -> branch gate -> index table entry`. Variant support is mostly implemented by swapping descriptor tables and, for APQ8064, enabling extra clocks/resets plus different HFPLL layouts.
