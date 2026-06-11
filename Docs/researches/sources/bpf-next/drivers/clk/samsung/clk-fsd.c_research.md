# Research: sources/bpf-next/drivers/clk/samsung/clk-fsd.c

Source group: `group-001178-79976169f591`
Grouped report: `Docs/researches/groups/group-001178-79976169f591_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-fsd.c`
- Purpose: CCF driver for the Tesla/Samsung FSD SoC. It defines the root CMU plus PERIC, FSYS0, FSYS1, IMEM, MFC, and CAM_CSI domains, including PLLs, muxes, dividers, gates, and a few fixed-rate sources.
- Important symbols: `cmu_cmu_info` is the root shared-clock domain with four shared PLLs; `peric_cmu_info`, `fsys0_cmu_info`, `fsys1_cmu_info`, `imem_cmu_info`, `mfc_cmu_info`, and `cam_csi_cmu_info` describe leaf/power-domain blocks; `CLKS_NR_*` tie internal arrays to `dt-bindings/clock/fsd-clk.h`.
- Dependencies: same Samsung clock framework helpers plus `fsd-clk.h`. This file relies heavily on named parent clocks exported from the root CMU such as `dout_cmu_pll_shared0_div4`, `dout_cmu_peric_shared1div36`, and `dout_cmu_imem_*`.
- Integration role: `fsd_clk_cmu_init()` registers the root CMU early with `CLK_OF_DECLARE`, and `fsd_clk_imem_init()` does the same for IMEM. Other domains are runtime-probed through `fsd_cmu_driver` and use `exynos_arm64_register_cmu()` after `of_device_get_match_data()`.
- Clock topology notes: the root `CMU_CMU` builds shared PLL outputs, second-stage dividers, and gates consumed by peripheral domains. `PERIC` fans those into EQOS, DMA, I2C, MCAN, SPI, UART, and TDM clocks; `FSYS0/1` handle UFS/PCIe/EQOS-related trees; `MFC` and `CAM_CSI` each add a local PLL and then gate many block-specific clocks.
- Risks: the driver is extremely string- and table-heavy, so silent parent-name typos or bad register offsets are the main hazard. There are a few visible odd spellings (`PHY0_OSCCLLK`, `shared0dive3`) that may be intentional but deserve verification because names are reused as parent references. Some gates are marked `CLK_IS_CRITICAL` (`imem_dma0/1`, `mfc_busd_gate`), so mistakes there can affect system stability rather than just device availability.
- Study notes: trace domains from root CMU outward; many leaf clocks are just gate wrappers around previously divided shared sources. Distinguish `samsung_cmu_register_one()` used for early always-needed blocks from `exynos_arm64_register_cmu()` used by the platform driver. No tests are included; validation would come from DT integration and successful consumer driver bring-up.
