## `sources/bpf-next/drivers/clk/meson/s4-peripherals.c`
- Purpose/integration: MMIO-backed common clock controller driver for Amlogic S4 peripheral clocks, registered through `meson_clkc_mmio_probe` with DT compatible `amlogic,s4-peripherals-clkc`. It defines the whole exported clock tree in `s4_peripherals_hw_clks[]`, wiring RTC/CEC low-rate clocks, SYS clocks, video/vpu/mali/media clocks, storage, SPI, PWM, SARADC, debug/gen, and many peripheral gate clocks indexed by `dt-bindings/clock/amlogic,s4-peripherals-clkc.h`.
- Important details/risks: Heavy use of `clk_regmap`, `meson_clk_dualdiv_ops`, `meson_vid_pll_div_ro_ops`, fixed-factor clocks, and `MESON_PCLK`/`MESON_COMP_*` macros; several clocks are explicitly read-only because ROM/security makes writes crash the system (`sys_clk`, `fixed`-style sources). Study parent tables with skipped indices (`s4_sysclk_parents_val_table`, CTS/HDMI tables) and the many `CLK_IGNORE_UNUSED` gates, since mismatched DT IDs, parent index assumptions, or clearing “historical” ignore flags can break boot-critical hardware.

## `sources/bpf-next/drivers/clk/meson/s4-pll.c`
- Purpose/integration: Defines the S4 PLL provider block, exported under `amlogic,s4-pll-clkc`, covering fixed PLL/fclk derivatives, GP0, HIFI, HDMI PLLs, and MPLL0-3. `s4_pll_hw_clks[]` is the ABI surface consumed by peripheral drivers via the DT binding header.
- Important details/risks: `s4_fixed_pll_dco`/`s4_fixed_pll` use read-only ops because firmware programs security-sensitive PLL registers that must not be rewritten; other PLLs rely on `meson_clk_pll_ops`/`meson_clk_mpll_ops` plus hard-coded init sequences (`s4_*_init_regs`). Rate behavior is tightly coupled to register field layouts, power-of-two divider semantics, and multiplier ranges; wrong init sequences or changing RO assumptions would risk lock failure or system crashes.

## `sources/bpf-next/drivers/clk/meson/sclk-div.c`
- Purpose/integration: Implements a reusable “sample clock generator divider” clock op set, `meson_sclk_div_ops`, for Meson hardware where register value `0` means disabled and nonzero values are zero-based dividers. Supports optional duty-cycle programming for LR-clock variants through `meson_sclk_div_data`.
- Important details/risks: Core logic caches divider/duty state in software (`cached_div`, `cached_duty`) and only writes hardware on enable or active rate changes; `determine_rate` may round parent rates if `CLK_SET_RATE_PARENT` is set. The duty-cycle math depends on `hi` being applicable and on divider values never dropping below 2; mis-sized `parm` fields or stale cached state across firmware/bootloader changes are the main study points.

## `sources/bpf-next/drivers/clk/meson/sclk-div.h`
- Purpose/integration: Header defining `struct meson_sclk_div_data` and exporting `meson_sclk_div_ops` for regmap-backed sample dividers. The struct binds divider field, optional duty-cycle `hi` field, and cached runtime state used by `sclk-div.c`.
- Important details/risks: This is a thin ABI between SoC clock descriptions and the generic ops implementation; callers must correctly populate `parm` widths and initialize clock flags to match the hardware gating semantics. `cached_div`/`cached_duty` are implementation-critical, so external code should treat them as private state owned by the ops.

## `sources/bpf-next/drivers/clk/meson/t7-peripherals.c`
- Purpose/integration: Peripheral clock controller for Amlogic T7, bound as `amlogic,t7-peripherals-clkc`, with exported IDs in `t7_peripherals_hw_clks[]`. Compared with S4 it covers T7-specific domains such as DSPA/DSPB, Anakin, MIPI CSI PHY/ISP, more SPICC instances, AO PWM banks, and updated system gate inventory.
- Important details/risks: Reuses Meson composite clock macros and dual-divider RTC/CEC patterns, but parent naming and topology differ (`gp1`, `vid_pll0`, `sys`, `fix`, external RMII pad). Study the clock-ID mapping array carefully: it is the externally consumed ABI; risks include sparse/nonlinear parent tables (`t7_eth_rmii_parents_val_table`), muxes marked `CLK_SET_RATE_NO_REPARENT`, and critical system gates like `sys_gic` that must never be disabled.

## `sources/bpf-next/drivers/clk/meson/t7-pll.c`
- Purpose/integration: T7 PLL provider split by multiple compatibles (`amlogic,t7-gp0-pll`, `t7-gp1-pll`, `t7-hifi-pll`, `t7-pcie-pll`, `t7-mpll`, `t7-hdmi-pll`, `t7-mclk-pll`). Each compatible selects a different `meson_clkc_data` block exposing the corresponding `clk_hw` array.
- Important details/risks: Major symbols are the PLL DCO/divider pairs, specialized init register sequences, `t7_pcie_pll_init_regs` with strict enable ordering/delays, and the T7-only MCLK PLL subtree (`mclk_pll`, `mclk_0/1`). Risk is concentrated in hardware-specific register semantics: GP1/MCLK use different multiplier ranges and lock bits, PCIe PLL requires exact sequencing, and the multiple compatible strings mean DT wiring must match the intended PLL block precisely.

## `sources/bpf-next/drivers/clk/meson/vclk.c`
- Purpose/integration: Provides reusable Meson VCLK gate/divider ops that add reset side effects around enable/disable. Exported symbols are `meson_vclk_gate_ops` and `meson_vclk_div_ops`.
- Important details/risks: Gate enable does a reset pulse after setting enable; divider enable clears reset then enables, while disable does the reverse. Rate calculation delegates to generic divider helpers but reads/writes fields through `meson_parm_*`; the main study point is that these ops embody hardware sequencing rules, so using plain gate/divider ops instead would miss mandatory reset transitions.

## `sources/bpf-next/drivers/clk/meson/vclk.h`
- Purpose/integration: Defines `meson_vclk_gate_data` and `meson_vclk_div_data`, the regmap field descriptions consumed by `vclk.c`. It is the declarative interface for SoC-specific VCLK descriptions.
- Important details/risks: Both structs require correct `parm` wiring for enable/reset/div fields; divider tables and flags mirror generic `clk_divider` behavior except hiword-mask semantics are intentionally ignored. Misdeclared bitfields would corrupt both rate programming and reset sequencing.

## `sources/bpf-next/drivers/clk/meson/vid-pll-div.c`
- Purpose/integration: Implements read-only recalc logic for a programmable fractional video PLL divider using a hard-coded table of known `(val, sel) -> multiplier/divider` encodings. Exported op set is `meson_vid_pll_div_ro_ops`.
- Important details/risks: `_get_table_val()` is a strict decoder over `vid_pll_div_table`; `meson_vid_pll_div_recalc_rate()` returns zero on unknown register combinations and logs only at debug level. The file intentionally does not support programming new divider states, so consumers like S4 video clocks rely on firmware/bootloader-established valid encodings.

## `sources/bpf-next/drivers/clk/meson/vid-pll-div.h`
- Purpose/integration: Header for the video PLL divider helper, defining `struct meson_vid_pll_div_data` with `val` and `sel` fields and declaring `meson_vid_pll_div_ro_ops`.
- Important details/risks: Minimal API surface; the correctness of all derived video rates depends entirely on `val`/`sel` pointing at the right register fields. Since only RO ops are exported here, writable use cases would need a separate implementation.

## `sources/bpf-next/drivers/clk/microchip/Kconfig`
- Purpose/integration: Declares Microchip clock-driver build options. `COMMON_CLK_PIC32` is auto-enabled for `MACH_PIC32`; `MCHP_CLK_MPFS` is a selectable PolarFire SoC clock driver depending on `ARCH_MICROCHIP || COMPILE_TEST` and `MFD_SYSCON`, and selects `AUXILIARY_BUS` plus `REGMAP_MMIO`.
- Important details/risks: This file is the build-time feature gate for the Microchip subtree; `default y` on MPFS means the driver is usually present in relevant kernels. Dependency mismatches here directly control whether DT compatibles in the corresponding C files will ever probe.

## `sources/bpf-next/drivers/clk/microchip/Makefile`
- Purpose/integration: Build wiring for Microchip clock objects: PIC32 common core (`clk-core.o`), PIC32MZDA driver, and MPFS drivers (`clk-mpfs.o`, `clk-mpfs-ccc.o`).
- Important details/risks: `CONFIG_MCHP_CLK_MPFS` builds two distinct drivers, so the MPFS clock stack is intentionally split across the MSS clock controller and CCC block. Any Kconfig or object-name drift here would silently drop probe support despite correct source code.

## `sources/bpf-next/drivers/clk/microchip/clk-core.c`
- Purpose/integration: Shared PIC32 clock framework implementing several custom `clk_ops`: peripheral bus clocks (`pic32_pbclk_ops`), reference oscillators (`pic32_roclk_ops`), system PLL (`pic32_spll_ops`), system mux clock with slew handling (`pic32_sclk_ops`/`pic32_sclk_no_div_ops`), and secondary oscillator (`pic32_sosc_ops`). It also provides the `*_register()` helpers used by board/SoC drivers like `clk-pic32mzda.c`.
- Important details/risks: This file manipulates protected MMIO registers with `pic32_syskey_unlock()`, polls readiness/lock bits, and uses the global `pic32_sclk_hw` to block SPLL retuning while it is the active sysclk parent. Study the arithmetic helpers (`roclk_calc_div_trim`, `spll_calc_mult_div`) and the parent-switching code paths carefully; risks are concurrency around `reg_lock`, hardware timeout handling, and operations performed while CPU/system clocks are actively transitioning.

## `sources/bpf-next/drivers/clk/microchip/clk-core.h`
- Purpose/integration: Declares common PIC32 clock data structures (`pic32_clk_common`, descriptor structs for sys PLL/sysclk/ref osc/peripheral/sec osc) plus exported ops/register helpers.
- Important details/risks: This header is the contract between SoC-specific registration code and the generic implementation in `clk-core.c`; descriptor fields are raw register offsets and must match the target SoC layout exactly. It also exposes which clock types support custom ops versus generic parent/divider composition.

## `sources/bpf-next/drivers/clk/microchip/clk-mpfs-ccc.c`
- Purpose/integration: Driver for the PolarFire SoC Clock Conditioning Circuitry (`microchip,mpfs-ccc`), registering two CCC PLLs and four post-divided outputs per PLL as a clock provider using `devm_of_clk_add_hw_provider()`.
- Important details/risks: PLLs are modeled with custom recalc/get_parent ops over relaxed MMIO reads, while outputs are standard `clk_divider` instances protected by `mpfs_ccc_lock`. `mpfs_ccc_register_outputs()` packs output clocks into `hw_data.hws` using ID arithmetic (`id - 2`); the comment already warns that sparse IDs or future DLL additions could break this assumption, making ID layout the key study risk.

## `sources/bpf-next/drivers/clk/microchip/clk-mpfs.c`
- Purpose/integration: Main PolarFire MSS/core-complex clock driver (`microchip,mpfs-clkcfg`), exposing the MSS PLL internal clock, its four outputs, CFG divider clocks (CPU/AXI/AHB/RTCREF), and a large set of peripheral gate clocks. It supports both current syscon-based DT format and an older two-resource format.
- Important details/risks: Important symbols are `mpfs_clk_regmap_config`, divider tables for CPU/AXI/AHB/RTCREF, `CLK_MSSPLL_INTERNAL` as an internal-only ID, and the critical peripheral gates marked `CLK_IS_CRITICAL`. Risks include dual probe paths with different resource expectations, regmap bit-update correctness for divider programming, and preserving critical clocks such as DDRC/FIC/RTC/UART0 that are documented as unsafe to gate.

## `sources/bpf-next/drivers/clk/microchip/clk-pic32mzda.c`
- Purpose/integration: SoC-specific clock driver for `microchip,pic32mzda-clk`, building the PIC32MZDA clock topology from fixed-rate roots, FRC divider, PLL input mux, system PLL, system clock mux, PB bus clocks, REF oscillators, and optional SOSC. It publishes a onecell provider and clkdev aliases for all IDs in `microchip,pic32-clock.h`.
- Important details/risks: The file is mostly descriptor assembly over `clk-core.c` helpers; notable pieces are the reference-oscillator parent maps, `sys_mux_clk` slew configuration, forced enabling of “critical” clocks `PB2CLK` and `PB7CLK`, and an NMI notifier for failsafe clock monitor events. Risks are old-style direct `clk_register_*` usage plus manual provider setup, optional SOSC behavior gated by DT property `microchip,pic32mzda-sosc`, and dependence on trap/NMI infrastructure for fault reporting only, not recovery.

## `sources/bpf-next/drivers/clk/mmp/Kconfig`
- Purpose/integration: Single Kconfig entry for Marvell PXA1908 clock support (`COMMON_CLK_PXA1908`), depending on `ARCH_MMP || COMPILE_TEST` and OF, with `default y` on ARM64 MMP builds.
- Important details/risks: This is purely build plumbing, but it gates the PXA1908-specific objects listed in the Makefile. Dependency changes here would disable those clock providers without touching source.

## `sources/bpf-next/drivers/clk/mmp/Makefile`
- Purpose/integration: Build map for the MMP clock subsystem: common helper objects are always built in this directory, while SoC-specific clock providers are conditioned on config symbols like `COMMON_CLK_PXA1908`, `COMMON_CLK_MMP2`, and `MACH_MMP_DT`.
- Important details/risks: `obj-y` means core helpers such as `clk-apbc.o`, `clk-apmu.o`, and `clk.o` are unconditional once the directory is entered. Any reorganization must preserve these always-built dependencies or SoC-specific files will fail to link.

## `sources/bpf-next/drivers/clk/mmp/clk-apbc.c`
- Purpose/integration: Implements APB peripheral clock prepare/unprepare sequencing for Marvell MMP APBC registers and exposes `mmp_clk_register_apbc()`. The clock type controls functional clock, APB bus clock, optional power bit, and reset deassertion with required delays.
- Important details/risks: Register ordering matters: enable path sets power/FNCLK, delays, sets APBCLK, delays, then clears reset unless `APBC_NO_BUS_CTRL`; disable path clears FNCLK/power before APBCLK. Shared-register locking is optional but important because mux clocks can share the same register; missing locks or wrong flag selection (`APBC_POWER_CTRL`, `APBC_NO_BUS_CTRL`) risks transient peripheral hangs.

## `sources/bpf-next/drivers/clk/mmp/clk-apmu.c`
- Purpose/integration: Minimal AXI peripheral gate implementation for MMP APMU registers, exposing `mmp_clk_register_apmu()` with simple enable/disable ops that set or clear an `enable_mask`.
- Important details/risks: Unlike APBC, there is no reset or rate logic here; it is a pure gated clock wrapper over a raw MMIO register plus optional lock. The main study note is that `rst_mask` exists in `struct clk_apmu` but is unused in this file, suggesting either legacy structure carryover or missing future functionality.
