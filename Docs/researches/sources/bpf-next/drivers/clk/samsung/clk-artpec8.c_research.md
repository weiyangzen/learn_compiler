# Research: sources/bpf-next/drivers/clk/samsung/clk-artpec8.c

Source group: `group-001171-1d66f7c1f4eb`
Grouped report: `Docs/researches/groups/group-001171-1d66f7c1f4eb_research.md`

## `sources/bpf-next/drivers/clk/samsung/clk-artpec8.c`
- Purpose: ARTPEC-8 SoC Common Clock Framework description. It models each CMU domain as static tables of PLLs, muxes, dividers, fixed clocks, and gates, then registers them either via early `CLK_OF_DECLARE()` for IMEM or a platform driver for the other domains.
- Important symbols: `CMU_*_NR_CLK` define one-past-last clock ID contracts against `dt-bindings/clock/axis,artpec8-clk.h`. Each domain has a `*_clk_regs[]` save/init list and a `struct samsung_cmu_info` (`cmu_cmu_info`, `cmu_bus_info`, `cmu_core_info`, `cmu_cpucl_info`, `cmu_fsys_info`, `cmu_imem_info`, `cmu_peri_info`).
- CMU_CMU role: top-level source generation. It defines shared PLLs (`fout_pll_shared0/1`, `fout_pll_audio`), parent-name sets via `PNAME(...)`, one fixed-factor OTP clock, then the fan-out mux/divider tree feeding downstream domains such as BUS, CORE, CPUCL, FSYS, IMEM, and PERI.
- Domain details: CPUCL adds its own PLL plus critical gates for cluster/debug/CSSYS clocks; FSYS models storage/network/PCIe/USB clocks with many critical gates; IMEM only exposes muxes and critical timer/TMU gates; PERI combines audio/display/IP sources and gates UART/SPI/I2C/I2S/DSIM-related clocks.
- Dependencies/integration: depends on Samsung clock helper macros and registration APIs from `clk.h` and `clk-exynos-arm64.h`, plus DT compatible matching through `artpec8_cmu_of_match`. `artpec8_cmu_probe()` uses `of_device_get_match_data()` and `exynos_arm64_register_cmu()` to bind each CMU instance.
- Risks/anomalies: correctness is heavily string-coupled because parent links are passed as literal clock names; a typo silently miswires the tree. Critical clocks are marked with `CLK_IS_CRITICAL`, so bad parent/divider choices here can affect bring-up, console, PCIe, MMC, or debug visibility.
- Study notes: this file is mostly declarative. Read it as a graph builder: register offset constants -> parent name arrays -> `MUX`/`DIV`/`GATE` entries -> `samsung_cmu_info` -> DT compatible registration path.
