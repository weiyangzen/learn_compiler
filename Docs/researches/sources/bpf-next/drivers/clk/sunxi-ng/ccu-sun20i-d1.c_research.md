# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1.c

Source group: `group-001186-079b6367ea0d`
Grouped report: `Docs/researches/groups/group-001186-079b6367ea0d_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1.c`
Main CCU driver for Allwinner D1/R528/T113, defining a large SoC clock tree: PLLs, CPU/AXI/APB roots, multimedia clocks, storage, serial, audio, USB, display, CSI, DSP, RISC-V, fanout outputs, plus reset mappings and exported clock IDs. The file mixes declarative clock descriptions (`struct ccu_*`, `SUNXI_CCU_*` macros, fixed-factor clocks) with probe-time hardware sanitization.

Key implementation points are the modeled PLL families (`pll_cpux`, `pll_ddr0`, `pll_periph0`, video/audio/VE PLLs), the huge `sun20i_d1_hw_clks` onecell map, the reset table keyed by dt-binding indices, and `sun20i_d1_ccu_probe()`, which forces hardware into a supported configuration before registration. That probe explicitly sets PLL enable/lock bits, forces undocumented/testing-only dividers to fixed values, fixes `PLL_AUDIO0` defaults, adjusts fanout state, then registers a mux notifier so RISC-V temporarily bypasses CPU PLL changes. Dependencies include generic Linux MMIO/clk APIs, sunxi CCU helper ops, and `../clk.h` plus dt-bindings from the companion header. Main risks are hidden hardware assumptions: several comments note unmodeled key fields, forced divider values, critical ungated paths, and special reparenting during rate changes; those choices are correct only if the datasheet assumptions hold. Study note: the comments are essential here because they explain where the software model intentionally diverges from raw register capability.
