## `sources/bpf-next/drivers/clk/stm32/stm32mp13_rcc.h`
STM32MP13 RCC register map and bitfield catalog for the clock/reset controller. It defines the MMIO offsets for almost every RCC block (`RCC_PLL*`, `RCC_MP_*EN*`, `RCC_*RST*`, `RCC_*SECSR`, `RCC_VERR/IDR/SIDR`) plus field macros built from `BIT()`, `GENMASK()`, and explicit `*_SHIFT` constants.

This header is the hardware ABI for STM32MP13 clock, reset, low-power, and security handling. The most important symbols are the security/privilege-adjacent registers (`RCC_SECCFGR`, `*_SECSR`, secure/non-secure enable banks), PLL configuration fields, mux/divider selectors, and paired `SETR/CLRR` registers that imply write-one set/clear semantics. Main risk is silent misuse of offsets or field widths: many blocks are duplicated across APB/AHB/security/LP domains, and several fields require matching `MASK`+`SHIFT` handling rather than raw bit writes. Study note: the file is easier to reason about by grouping it into register families rather than reading linearly.

## `sources/bpf-next/drivers/clk/stm32/stm32mp21_rcc.h`
STM32MP21 RCC offset table only: it enumerates a very large MMIO layout but does not define field-level masks or shifts. Notable areas are security/privilege/config-lock registers (`RCC_SECCFGR*`, `RCC_PRIVCFGR*`, `RCC_RCFGLOCKR*`), many per-resource CID/semaphore registers (`RCC_RxCIDCFGR`, `RCC_RxSEMCR`), reset/status blocks, peripheral `*CFGR` registers, crossbar/pred/fine-divider blocks, frequency-calibration blocks, and PLL2/4/5/6/7/8 configuration ranges.

Dependencies are minimal at compile time because these are plain `#define`s, but runtime code using this header must know the bit layout from elsewhere. Integration role is to pin down the register ABI for a newer STM32 RCC design with stronger isolation and clock-routing features than MP13. Risk is high maintenance burden: skipped numbering (`R72`, `R80`-`R82`, etc.) and the sheer volume of offsets make copy/paste or SoC-revision drift hard to spot. Study note: unlike MP13, this file is mostly address topology, not programming semantics.

## `sources/bpf-next/drivers/clk/stm32/stm32mp25_rcc.h`
STM32MP25 RCC register offset map, structurally similar to MP21 but with additional resources and blocks. Compared with MP21 it adds more CID/SEM register pairs, extra reset/state registers (`RCC_C1P1RSTCSETR`, `RCC_D3DCR/DSR`), more SRAM/LP SRAM config blocks, more peripheral `*CFGR` registers, extra PLL3 and wider I/O/media/PCIe/USB3 coverage.

Like the MP21 header, this is a raw address contract rather than a full field definition header. It integrates as the SoC-specific register layout that higher-level STM32 clock/reset code will target. Risks are the same but amplified by variant skew: MP21 and MP25 are visually similar enough that accidental cross-SoC reuse would compile cleanly while touching wrong registers. Study note: treat this as a versioned register database and diff it against MP21 by subsystem, not by line number.

## `sources/bpf-next/drivers/clk/sunxi-ng/Kconfig`
Kconfig menu for Allwinner `sunxi-ng` clock controller support. `SUNXI_CCU` is the top-level tristate, selects `RESET_CONTROLLER`, defaults on `ARCH_SUNXI`, and gates a long list of SoC-specific CCU/PRCM drivers with architecture or `COMPILE_TEST` dependencies.

Important configuration symbols are the per-SoC entries such as `SUN20I_D1_CCU`, `SUN20I_D1_R_CCU`, `SUN50I_A100_CCU`, `SUN50I_A100_R_CCU`, `SUN4I_A10_CCU`, and the special `SUN5I_CCU` boolean that requires `SUNXI_CCU=y`. Integration role is build-time feature selection and module composition; it directly drives the `Makefile` object list. Risk points are dependency asymmetry and symbol type differences (`bool` vs `tristate`), which can change link behavior and modularity. Study note: PRCM/R variants are split into separate drivers rather than hidden inside the main SoC symbols.

## `sources/bpf-next/drivers/clk/sunxi-ng/Makefile`
Build recipe for the `sunxi-ng` clock subsystem. It first assembles the shared `sunxi-ccu` core from common clock-type implementations (`ccu_div.o`, `ccu_gate.o`, `ccu_mux.o`, `ccu_nm.o`, etc.) plus reset support, then conditionally adds one module/object per SoC family.

The key integration detail is the two-level mapping: `obj-$(CONFIG_...) += sun50i-a100-ccu.o`, then `sun50i-a100-ccu-y += ccu-sun50i-a100.o`. That means each SoC driver is a thin wrapper object built from one implementation file, while the common library lives in `sunxi-ccu.o`. Risk is configuration/build skew: adding a new Kconfig symbol without both `obj-*` and `*-y` entries leaves dead config. Study note: `SUN9I_A80_CCU` is unusual because it builds three related objects.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.c`
PRCM/R-domain CCU driver for Allwinner D1/R528/T113. It defines a small clock tree rooted in `r_ahb` and `r_apb0`, peripheral gates for timer/TWD/PPU/IR/RTC/CPUCFG, a reset map, a `clk_hw_onecell_data` export table, and a standard `platform_driver` probe using `devm_sunxi_ccu_probe()`.

Important symbols are the `SUNXI_CCU_MP_DATA_WITH_MUX` root clocks, the gated bus clocks, `sun20i_d1_r_ccu_desc`, and the reset offsets that pair with the same register blocks. Dependencies are Linux clock-provider/platform APIs plus the sunxi CCU helper layers (`ccu_common.h`, `ccu_reset.h`, `ccu_gate.h`, `ccu_mp.h`) and dt-binding IDs from `ccu-sun20i-d1-r.h`. Risk is low-level register coupling: enable/reset bits share registers but occupy different bit positions, so descriptor mistakes would be hard to diagnose. Study note: this file is intentionally much smaller than the main D1 CCU because it only covers the always-on/PRCM island.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.h`
Small ID-mapping header for the D1 R-domain CCU. It imports clock/reset dt-bindings, defines one local alias `CLK_R_APB0`, and sets `CLK_NUMBER` from the last exported clock ID.

Its integration role is to reconcile dt-binding numbering with the local `clk_hw_onecell_data` indices used in `ccu-sun20i-d1-r.c`. Risk is index drift: if dt-binding headers change and `CLK_NUMBER` or the local alias does not, the exported onecell table can become sparse or mismatched. Study note: the header exists mostly to bridge numbering gaps rather than describe hardware.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1.c`
Main CCU driver for Allwinner D1/R528/T113, defining a large SoC clock tree: PLLs, CPU/AXI/APB roots, multimedia clocks, storage, serial, audio, USB, display, CSI, DSP, RISC-V, fanout outputs, plus reset mappings and exported clock IDs. The file mixes declarative clock descriptions (`struct ccu_*`, `SUNXI_CCU_*` macros, fixed-factor clocks) with probe-time hardware sanitization.

Key implementation points are the modeled PLL families (`pll_cpux`, `pll_ddr0`, `pll_periph0`, video/audio/VE PLLs), the huge `sun20i_d1_hw_clks` onecell map, the reset table keyed by dt-binding indices, and `sun20i_d1_ccu_probe()`, which forces hardware into a supported configuration before registration. That probe explicitly sets PLL enable/lock bits, forces undocumented/testing-only dividers to fixed values, fixes `PLL_AUDIO0` defaults, adjusts fanout state, then registers a mux notifier so RISC-V temporarily bypasses CPU PLL changes. Dependencies include generic Linux MMIO/clk APIs, sunxi CCU helper ops, and `../clk.h` plus dt-bindings from the companion header. Main risks are hidden hardware assumptions: several comments note unmodeled key fields, forced divider values, critical ungated paths, and special reparenting during rate changes; those choices are correct only if the datasheet assumptions hold. Study note: the comments are essential here because they explain where the software model intentionally diverges from raw register capability.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun20i-d1.h`
D1 main CCU numbering header. It imports the clock/reset dt-bindings and defines `CLK_NUMBER` as `CLK_BUS_CAN1 + 1`, matching the highest exported ID expected by the main driver.

Its job is purely index bookkeeping for the onecell export table and reset namespace used by `ccu-sun20i-d1.c`. Risk is that the file encodes an ABI assumption: the last public clock ID is `CLK_BUS_CAN1`, even though the C file internally defines many more derived clocks. Study note: only clocks meant for DT consumers need stable exported indices; internal helper clocks do not.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun4i-a10.c`
Large dual-SoC CCU driver covering both Allwinner A10 (`sun4i`) and A20 (`sun7i`) from one source. It defines shared and variant-specific PLLs, bus clocks, module gates, media clocks, DRAM gates, fixed-factor derivatives, two separate `clk_hw_onecell_data` tables, a shared reset map, and two `sunxi_ccu_desc` descriptors selected by OF match data.

Important symbols include the shared clock descriptors (`pll_core_clk`, `pll_audio_base_clk`, `pll_periph_base_clk`, `cpu_clk`, `ahb_*`, `apb*`, media clocks), variant-specific alternatives (`pll_ve_sun4i_clk` vs `pll_ve_sun7i_clk`, `ahb_sun4i_clk` vs `ahb_sun7i_clk`, `ir*_sun4i` vs `ir*_sun7i`), and the probe routine that forces audio PLL bias/divider settings and switches AHB parentage away from CPU/AXI. Dependencies are the full sunxi CCU clock-type stack including phase and sigma-delta helpers, plus OF match data selection. Risks are high because one file serves two close-but-different register models: many clocks are commented as “not present”, “undocumented”, or variant-only, so table mismatches or wrong descriptor selection would silently expose invalid clocks. Study note: understanding this file is easiest if split into three layers: PLL/root topology, peripheral/module clocks, then A10 vs A20 export differences.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun4i-a10.h`
Shared numbering header for the A10/A20 CCU driver. It imports A10 and A20 dt-binding clock headers plus A10 reset bindings, then defines local index aliases for nontrivial exported/internal clocks and separate `CLK_NUMBER_SUN4I`/`CLK_NUMBER_SUN7I` limits.

The important detail is that some clocks are “exported” from common clock code and therefore skipped in the local numbering comments; this header documents those holes explicitly. Integration role is to keep the two onecell tables in `ccu-sun4i-a10.c` aligned with their respective DT ABIs. Risk is subtle numbering drift because one file serves two SoCs with different exported endpoint counts. Study note: the comments about exported ranges are more informative than the raw defines.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.c`
PRCM/R-domain CCU driver for Allwinner A100. It builds a small always-on tree around `r_cpus`, `r_ahb`, `r_apb1`, and `r_apb2`, then exposes gates/muxes for timer, TWD, PWM, PPU, UART, I2C, IR RX, and RTC plus the matching reset lines.

Important implementation details are the variable predivider handling on `r_cpus_clk`/`r_apb2_clk`, the fixed-factor `r_ahb`, and the split between parent-data-based gates and plain string-parent gates. Dependencies are the sunxi CCU divider/gate/mp/nm helpers and dt-binding indices from the companion header. Risk is moderate: the commented omission of exported `APB1` “for R_PIO” shows that the visible tree is intentionally incomplete from a hardware perspective. Study note: compare this file with `ccu-sun20i-d1-r.c`; both follow the same PRCM-driver pattern, but A100 adds more parent-routing logic.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100-r.h`
A100 R-domain ID header. It imports dt-binding clock/reset headers, pins `CLK_R_CPUS` and `CLK_R_AHB` indices explicitly, skips one index for an externally exported `APB1`, defines `CLK_R_APB2`, and computes `CLK_NUMBER` from the last RTC bus clock.

This is another ABI bookkeeping layer for the onecell export table. The main study point is the intentional numbering gap: consumers rely on dt-binding numbering, not on contiguous local declarations. Risk is accidental reuse of the reserved/implicit slot if the driver is extended.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100.c`
Main A100 CCU driver, structurally similar to the D1 driver but with different PLL topology and peripheral mix. It models CPU/DDR/peripheral/GPU/video/VE/COM/audio PLLs, root buses, module clocks for storage/serial/audio/USB/display/CSI, large onecell exports, reset mappings, and probe-time hardware conditioning plus clock-change notifiers.

The most important symbols are the PLL register constants and bit definitions, the SDM-enabled PLL descriptions (`pll_com_clk`, `pll_audio_clk`), the fixed-factor derivatives (`osc12M`, `pll_periph*2x`, `pll_video*_{2x,4x}`, `pll_com_audio`), and the probe logic. That probe enables/locks all PLLs, programs a specific SDM pattern for `pll-periph1`, forces video PLL test dividers off, fixes audio PLL `m0/m1`, forces OHCI source bits to a known value, then registers a PLL gate notifier and CPU mux notifier for safe DVFS transitions. Dependencies are Linux MMIO/clk APIs and the sunxi CCU framework; integration role is the primary A100 clock/reset provider exposed through `"allwinner,sun50i-a100-ccu"`. Main risks are hardware-policy assumptions baked into probe-time writes, especially around undocumented or “mysterious” muxes, SDM programming, and critical clocks that must stay stable during parent/rate changes. Study note: the comments around each PLL are the key to understanding what the driver models faithfully versus what it clamps to safe defaults.

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu-sun50i-a100.h`
A100 main CCU numbering header. It imports dt-binding clock/reset headers, assigns exported indices for root and derived PLL clocks, CPU and bus clocks, notes which clocks are exported elsewhere or intentionally omitted, and defines `CLK_NUMBER` from `CLK_CSI_ISP + 1`.

Its integration role is stable ABI numbering for the large `sun50i_a100_hw_clks` table. The noteworthy aspect is the deliberate sparsity: comments mark clocks exported for PRCM or PIO and explain why some obvious internal clocks do not get local IDs. Risk is ABI fragility if new exported clocks are inserted without preserving existing numbering. Study note: read this header alongside the onecell table, not in isolation.
