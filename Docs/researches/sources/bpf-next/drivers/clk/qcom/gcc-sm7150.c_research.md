# Research: sources/bpf-next/drivers/clk/qcom/gcc-sm7150.c

Source group: `group-001150-d4c9d6d64a06`
Grouped report: `Docs/researches/groups/group-001150-d4c9d6d64a06_research.md`

## `sources/bpf-next/drivers/clk/qcom/gcc-sm7150.c`
- Purpose: Qualcomm GCC driver for SM7150 that models the SoC’s global clock controller, reset controller, and several power domains for PCIe, UFS, USB, storage, QUPV3, GPU/NPU, and voltage-sensor related clocks.
- Important symbols/configuration: root PLLs are `gpll0`, `gpll6`, and `gpll7`, all FABIA-based. `gpll0_out_even` exposes richer post-dividers than SM6350, and `gcc_pll0_main_div_cdiv` is a fixed-factor `/2` clock published separately through `gcc_sm7150_hws[]`; that is the main structural difference from the other two files. `gcc_sm7150_regmap_config.max_register = 0x1820b0`.
- Dependencies: explicit dependency on Qualcomm common clock helpers via `common.h`, plus the DT binding header `dt-bindings/clock/qcom,sm7150-gcc.h`. The ID-indexed arrays for clocks, resets, `clk_hws`, and GDSCs form the externally consumed ABI.
- Integration role: visible clock domains include two 8-lane QUPV3 wrappers, SDCC1/2/4, PCIe 0, UFS PHY, USB3 primary, TSIF, PDM, NPU/GPU, VS control/sensor rails, and interconnect-facing aggregator clocks. UFS “HW control” companions use `clk_branch_simple_ops`, marking them as lightweight gate companions rather than full branch clocks.
- Probe behavior: after mapping regmap, the driver disables GPLL0 active input to MM/NPU/GPU blocks through raw MISC-register writes at `0x09ffc`, `0x4d110`, and `0x71028`. It then force-enables several always-on branches (`CPUSS_GNOC`, camera/video/display AHB/XO, `GPU_CFG_AHB`) by address, registers DFS for 16 QUPV3 serial RCGs, and completes probe with `qcom_cc_really_probe()`. This file uses `subsys_initcall()`.
- Power/reset model: GDSCs include PCIe, UFS PHY, USB3 primary, and several votable MMU/TBU domains. Resets include an unusual `GCC_VIDEO_AXI_CLK_BCR` entry with explicit `.bit = 2` and `.udelay = 150`, showing reset handling is not always just a plain offset write.
- Risks: some always-on clocks manipulated in probe are not represented as named `clk_regmap` objects in the visible table, so the driver mixes modeled clocks with raw register policy. As in SM6350, no PLL configuration is performed here, so boot firmware must already have sane PLL programming. The large duplicated QUPV3/storage tables are also error-prone to manual edits.
- Study notes: `gcc_sm7150_hws[]` is worth noticing because it shows how non-regmap clocks are still exported into the controller description. The PCIe and VS-control sections are the most distinctive parts of this file compared with the SM6350/SM6375 variants.
