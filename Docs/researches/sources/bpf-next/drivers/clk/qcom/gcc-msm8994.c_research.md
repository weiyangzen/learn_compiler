# Research: sources/bpf-next/drivers/clk/qcom/gcc-msm8994.c

Source group: `group-001140-f2901381a05b`
Grouped report: `Docs/researches/groups/group-001140-f2901381a05b_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-msm8994.c`

- **Purpose:** Qualcomm GCC driver for MSM8994, with runtime trimming for MSM8992. Like the MSM8976 file, it is primarily a data model for the SoC clock tree plus probe-time compatibility adjustments.
- **Important symbols/configuration:** Root clocks are alpha PLLs: `gpll0_early`/`gpll0` and `gpll4_early`/`gpll4`, using `clk_alpha_pll_ops` and post-divider ops. Parent maps are simpler than MSM8976: mostly XO, GPLL0, and sometimes GPLL4.
- **Clock coverage:** The file defines clocks for UFS, USB3/USB2 HS, BLSP1/2 QUP and UART blocks, GP clocks, PCIe0/1, PDM, SDCC1-4, TSIF, and a few fabric/auxiliary outputs (`gpll0_out_mmsscc`, `gpll0_out_msscc`, PHY LDO gates). Most branches are 1-parent wrappers over an `rcg2` source.
- **Compatibility handling:** `gcc_msm8994_probe()` rewrites `gcc_msm8994_desc` when the compatible is `"qcom,gcc-msm8992"`. It NULLs unsupported UFS and PCIe1-related clocks, swaps the SDCC1 frequency table, and preserves ABI by leaving some enum slots present but intentionally `NULL`.
- **ABI preservation:** The `gcc_msm8994_clocks[]` table explicitly keeps `CONFIG_NOC_CLK_SRC`, `PERIPH_NOC_CLK_SRC`, and `SYSTEM_NOC_CLK_SRC` as `NULL` because they were historically exposed by header index but should not be managed. `gcc_msm8994_gdscs[]` does the same for `PCIE_GDSC`.
- **Power/reset integration:** GDSCs are limited to PCIe0, PCIe1, USB30, and UFS. Reset coverage is similarly small: USB3 PHY, MSS, PCIe PHYs, and QUSB2 PHY. Everything is collected in `gcc_msm8994_desc` and registered with `qcom_cc_probe()`.
- **Dependencies:** Pulls in `clk-alpha-pll.h`, `clk-rcg.h`, `clk-branch.h`, `gdsc.h`, `reset.h`, `common.h`, and the DT binding header `qcom,gcc-msm8994.h`. Parent discovery depends on firmware clock names such as `"xo"` and `"sleep"`.
- **Probe-time risks:** Probe mutates the global descriptor and several static clock structures in place, which is easy to follow but makes compatibility behavior stateful. That pattern assumes a single effective instance and makes the exact clock set depend on probe ordering.
- **Code-review risk worth verifying:** The MSM8992 override rewrites many `*_i2c_apps_clk_src.freq_tbl` pointers to `ftbl_blsp1_qup_spi_apps_clk_src_8992`, which is named like an SPI table rather than an I2C table. That may be intentional reuse, but from this file alone it looks like a copy/paste hazard and is a high-value verification point.
- **Study notes:** The key reading path is root PLLs -> parent maps -> per-subsystem `freq_tbl` blocks -> branch gates -> exported `gcc_msm8994_clocks[]` indices -> probe’s MSM8992 edits. If you are tracing a DT clock ID, jump straight to the export table first, then backtrack to its source RCG and frequency table.
