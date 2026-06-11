# Research: sources/bpf-next/drivers/clk/samsung/clk-artpec9.c

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-artpec9.c`
- Purpose: ARTPEC-9 clock-tree description, structurally similar to ARTPEC-8 but with a different CMU split: top CMU plus `BUS`, `CORE`, `CPUCL`, `FSYS0`, `FSYS1`, `IMEM`, and `PERI`.
- Important symbols: per-domain `CMU_*_NR_CLK` constants, register offset tables, parent-name `PNAME(...)` arrays, and domain descriptors such as `cmu_cmu_info`, `cmu_cpucl_info`, `cmu_fsys0_info`, `cmu_fsys1_info`, and `cmu_peri_info`. CPUCL has dual PLLs (`fout_pll0_cpucl`, `fout_pll1_cpucl`) and a small explicit rate table.
- Topology highlights: `CMU_CMU` creates the shared/aud PLL sources and large mux/divider fan-out; `FSYS0` handles EQOS/MMC/QSPI/SFMC/I3C/PWM-side clocks; `FSYS1` owns a dedicated PLL and PCIe/USB/UART/TZC/MMU clocks; `IMEM` includes CA5/GIC/MCT/TMU/IMEM gating; `PERI` covers DMA4DSIM, I3C2/3, I2C, SPI, and UART1/2.
- Integration role: same registration pattern as ARTPEC-8. `artpec9_cmu_probe()` binds most domains via platform driver and `exynos_arm64_register_cmu()`, while IMEM is early-registered with `CLK_OF_DECLARE()` and a NULL `dev`.
- Visible risks: there are several naming inconsistencies in literal parent strings that deserve scrutiny during bring-up. Examples visible in this file include `"mout_clk_pll_shared1"` vs the declared `"mout_clkcmu_pll_shared1"`, `"dout_pll_shared1_2"` vs the surrounding `*_div2` naming, and divider parents like `"gate_clkcmu_*"` even though no CMU_CMU gate clock table is declared here. Those look like integration hazards, not just cosmetic differences.
- Additional risk: `cmu_cmu_clk_regs[]` contains `CLK_CON_DIV_CLKCMU_VIO_AUDIO` twice, which is harmless for save/init iteration but suggests manual table maintenance and makes review harder.
- Study notes: compare this against ARTPEC-8 to see how SoC evolution changes only the declarative tables while reusing the same Samsung/Exynos registration framework.
