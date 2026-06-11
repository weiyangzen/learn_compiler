# Research: sources/bpf-next/drivers/clk/meson/c3-peripherals.c

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/c3-peripherals.c`
- Purpose: defines the Amlogic C3 peripheral clock controller as a large static clock tree rooted in MMIO registers, then exports it through `meson_clkc_mmio_probe` under `compatible = "amlogic,c3-peripherals-clkc"`.
- Important symbols/config: register offsets for RTC/system/AXI/peripheral domains; helper macros `C3_COMP_SEL`, `C3_COMP_DIV`, `C3_COMP_GATE`, `C3_SYS_PCLK`, `C3_AXI_PCLK`; composite trees for RTC 32K, generic clock, PWM A-N, SPICC, SPIFC, SD/eMMC, Ethernet, VOUT, codec, ISP/NNA/GE2D/VAPB; final ID map `c3_peripherals_hw_clks[]`.
- Dependencies: generic Meson helpers from `clk-regmap.h`, `clk-dualdiv.h`, `meson-clkc-utils.h`, plus clock IDs from `amlogic,c3-peripherals-clkc.h`. Most clocks are described as mux/div/gate chains using common clock framework ops.
- Integration role: this is the SoC-specific wiring layer that binds firmware parent names like `oscin`, `sysclk`, `fix`, `gp0`, `gp1`, `hifi`, `fdiv*` into the public peripheral clock IDs consumed by DT clients and other drivers.
- Risks: several comments mark hardware-management hazards: `sys_mmc_pclk` should not be touched in Linux, `sys_gic` is forced critical because the GIC driver does not manage it, and `c3_fclk_25m_div` notes broken divider semantics. Many gates are marked critical because disabling them can break CPU, interrupt, NIC, or DDR access paths.
- Study notes: the file follows a repeated Meson pattern of “parent select -> divider -> gate”, then flattens everything into a single `CLKID_*` lookup table. The RTC and generic-clock blocks are the most reusable examples of custom parent tables and nontrivial derived clocks.
