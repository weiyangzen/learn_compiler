# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm6375.c

Source group: `group-001150-d4c9d6d64a06`
Grouped report: `Docs/researches/groups/group-001150-d4c9d6d64a06_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm6375.c`
- Purpose: Qualcomm GCC driver for SM6375 with a broader clock tree than SM6350, especially around camera and video; it registers clocks, resets, and GDSCs for the SoC GCC block.
- Important symbols/configuration: multiple PLL families are used here. `gpll0/1/3/4/5/6/7/8/10/11` use Lucid-style registers, `gpll9` uses Zonda registers, and the probe explicitly programs `gpll8`, `gpll9`, `gpll10`, and `gpll11` through `clk_lucid_pll_configure()` / `clk_zonda_pll_configure()`. `lucid_vco[]`, `zonda_vco[]`, and the `alpha_pll_config` structs are the key fixed-rate configuration data.
- Dependencies: relies on the Qualcomm clock framework, regmap, and the DT binding header `dt-bindings/clock/qcom,sm6375-gcc.h`. As with other GCC drivers, the clock/reset/GDSC arrays are ABI-sensitive because consumer DT nodes use those IDs.
- Integration role: this file is camera-heavy. Visible clock groups include CAMSS AXI/CCI/MCLK/CSI PHY timer/TFE/OPE paths, QUPV3 wrappers, SDCC1/2, UFS PHY, USB3 primary, GPU/display, and Venus/Vcodec video clocks. Many camera clocks use `clk_rcg2_shared_ops`, reflecting shared/update-safe RCG handling.
- Probe behavior: maps registers, registers DFS for 12 QUPV3 serial RCGs, force-enables a few always-on branches with `qcom_branch_set_clk_en()` (`0x17028`, `0x2b004`, `0x1702c`), programs the PLLs mentioned above, then probes the clock controller. This file uses `subsys_initcall()`.
- Power/reset model: GDSCs cover USB3, UFS PHY, CAMSS top, Venus, Vcodec0, and several votable MMU/TBU domains. Reset coverage is broader than SM6350 and includes camera/video wrapper blocks, GPU, PDM, UFS, USB, and QUPV3 wrappers.
- Risks: maintenance cost is high because the camera/video portion contains many structurally similar RCG/branch definitions with only offsets changed. Some parent selections are encoded only by mux IDs while reusing the same `clk_hw` object, so it is easy to misunderstand “odd/even” style choices when reading tables. Some clocks are kept on by raw register writes rather than by named `clk_regmap` objects, which weakens discoverability.
- Study notes: start from `gcc_camss_*` to understand the camera hierarchy, then compare how video uses `gcc_video_venus_clk_src` and how QUPV3 reuses a shared serial rate table. `gcc_cpuss_ahb_postdiv_clk_src` and `gcc_usb30_prim_mock_utmi_postdiv_clk_src` are good examples of read-only divider nodes inserted between an RCG and consumers.
