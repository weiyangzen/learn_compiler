## `sources/bpf-next/drivers/pinctrl/sunplus/sppctl_sp7021.c`
Defines the SP7021 Sunplus pinctrl data tables: GPIO name/index lists, all-pin descriptors, pinmux-capable pin list, function groups, and the master `sppctl_list_funcs[]` function registry.

Important symbols/configuration: `D_PIS`, `D`, `P` generate pin names/IDs; `sppctl_gpio_list_s`, `sppctl_pins_gpio`, `sppctl_pins_all`, `sppctl_pmux_list_s` describe the exposed pin universe; many `pins_*` arrays plus `sp7021grps_*` group tables feed `FNCE(...)` entries; `sppctl_list_funcs[]` mixes flat mux functions (`FNCN`) and grouped functions (`FNCE`) and intentionally reserves the first two dummy slots for compatibility.

Dependencies/integration: depends on Linux pinctrl/GPIO headers plus local `sppctl.h` macros/types (`sppctl_grp`, `sppctl_func`, `EGRP`, `FNCN`, `FNCE`, `pinmux_type_*`). This file is data-only and is meant to be consumed by the common Sunplus pinctrl driver core.

Risks: register bit positions and group ordering are ABI-like and fragile; many groups overlap pins heavily, so mux conflicts are easy; the compatibility note means consumers may rely on stable function indices; `pins_spi42` uses `D(9, 8)`, which is outside the visible 0-7 per-bank pattern and aliases numerically to `D(10, 0)`, worth verifying against hardware docs.

Study notes: pin classes are split between GPIO-only/IOP-only and muxable pins; grouped functions encode register word, bit offset, and selection width in `FNCE`; this file is a good map of SP7021 peripheral-to-pin routing policy.

## `sources/bpf-next/drivers/pinctrl/sunxi/Kconfig`
Kconfig menu for Allwinner `sunxi` pinctrl drivers under `ARCH_SUNXI`.

Important symbols/configuration: hidden umbrella `PINCTRL_SUNXI` selects `PINMUX`, `GENERIC_PINCONF`, and `GPIOLIB`; each SoC/R-PIO option (`PINCTRL_SUN20I_D1`, `PINCTRL_SUN50I_A64_R`, etc.) selects the umbrella and often defaults on when matching machine/arch symbols are enabled.

Dependencies/integration: tied to platform config symbols like `MACH_SUN8I`, `ARM64 && ARCH_SUNXI`, or `RISCV && ARCH_SUNXI`; drives which objects the Makefile builds.

Risks: many entries are `default y` under matching arches, so support is often implicit rather than consciously selected; adding a new SoC requires keeping this file in sync with Makefile/object names.

Study notes: naming consistently distinguishes main PIO vs low-power/special `R` PIO blocks; the hidden core symbol centralizes subsystem dependencies.

## `sources/bpf-next/drivers/pinctrl/sunxi/Makefile`
Build manifest for the Allwinner pinctrl subtree.

Important symbols/configuration: always builds shared core objects `pinctrl-sunxi.o` and `pinctrl-sunxi-dt.o`; conditionally builds one SoC object per `CONFIG_PINCTRL_*` symbol.

Dependencies/integration: directly mirrors `Kconfig`; each SoC driver file contributes static pin tables plus a platform driver registration.

Risks: Kconfig/Makefile skew will silently drop support or leave dead config symbols; object ordering is simple, so all SoC specialization must happen inside the individual drivers.

Study notes: newer SoCs using DT-generated tables still depend on the same two shared core objects.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun20i-d1.c`
Pinctrl driver for the Allwinner D1 main PIO block, implemented as one large static pin/function table plus a small descriptor and probe wrapper.

Important symbols/configuration: `d1_pins[]` enumerates PB/PC/PD/PE/PF/PG pins with per-mux functions and IRQ bank mappings; `d1_irq_bank_map[] = { 1, 2, 3, 4, 5, 6 }`; `d1_pinctrl_data` sets `io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_CTL`; probe uses `sunxi_pinctrl_init_with_flags(..., SUNXI_PINCTRL_NEW_REG_LAYOUT)`; OF match is `"allwinner,sun20i-d1-pinctrl"`.

Dependencies/integration: depends on shared `pinctrl-sunxi.h` macros and core init helper; registers as a built-in platform driver and expects DT compatible matching.

Risks: the file is almost entirely declarative, so correctness depends on table accuracy; many pins multiplex between display, storage, audio, EMAC, UART, and debug roles, making DT pin state conflicts easy; new-register-layout flag means the core must interpret register offsets differently than older SoCs.

Study notes: D1 exposes dense multi-function reuse, especially around PB/PD/PE; IRQ routing is bank-mapped rather than assumed contiguous; the descriptor shows the minimal per-SoC contract the common core needs.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun4i-a10.c`
Shared pinctrl driver for A10, A20, and R40-class SoCs, using one superset table plus variant masks to express SoC-specific mux differences.

Important symbols/configuration: variant bits `PINCTRL_SUN4I_A10`, `PINCTRL_SUN7I_A20`, `PINCTRL_SUN8I_R40`; `sun4i_a10_pins[]` uses `SUNXI_FUNCTION_VARIANT(...)` heavily; descriptor enables `.irq_banks = 1`, `.irq_read_needs_mux = true`, `.disable_strict_mode = true`; probe passes the matched variant bitmask as flags to `sunxi_pinctrl_init_with_flags`.

Dependencies/integration: relies on `of_device_get_match_data()` to select the active SoC variant from one driver instance; built-in platform driver matches three compatibles.

Risks: variant gating is subtle and ABI-sensitive for existing DTs; comments note deliberate preservation of legacy names (`i2s` vs `i2s0`) and undocumented SPDIF functions, so cleanup could break old trees; `disable_strict_mode` suggests the hardware or binding model tolerates overlapping/permissive assignments.

Study notes: this file is the best example of the older sunxi strategy of one superset driver serving closely related SoCs; comments document where the table encodes hardware quirks rather than pure manual transcription.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a100-r.c`
Driver for the A100/R low-power PIO block (`PL` bank only).

Important symbols/configuration: `a100_r_pins[]` covers `L0-L11` with secure-domain style functions (`s_i2c0`, `s_uart0`, `s_jtag`, `s_pwm`, `s_cir`); descriptor sets `.pin_base = PL_BASE`, `.irq_banks = 1`, and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`; probe calls plain `sunxi_pinctrl_init`; `MODULE_DEVICE_TABLE(of, ...)` indicates modular autoload support.

Dependencies/integration: depends on shared sunxi core, DT compatible `"allwinner,sun50i-a100-r-pinctrl"`, and the `PL_BASE` numbering convention for R_PIO pins.

Risks: only one bank is represented, so numbering/base mistakes would affect all external consumers; low-power-domain pins often have firmware/PM dependencies not visible here.

Study notes: this is a compact example of an `R` controller: separate compatible, shifted pin base, small table, and usually fewer mux choices than main PIO.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a100.c`
Main A100 PIO pinctrl driver with broad storage, display, audio, EMAC, CSI, and UART mux coverage.

Important symbols/configuration: `a100_pins[]` spans banks B through H; `a100_irq_bank_map[] = { 1, 2, 3, 4, 5, 6, 7 }`; descriptor sets `.irq_banks = 7`, explicit `irq_bank_map`, and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`; probe uses `sunxi_pinctrl_init`; module OF table targets `"allwinner,sun50i-a100-pinctrl"`.

Dependencies/integration: standard sunxi shared core pattern; pin functions show cross-subsystem integration with NAND/MMC/SPI, LVDS/DSI/LCD, multiple I2S blocks, DMIC, EMAC, JTAG, and CSI.

Risks: high pin-function density means DT state conflicts are common; several pins are reused for debug/bist/pll lock, which are easy to misconfigure if copied blindly; explicit IRQ bank map means bank-to-GIC wiring is nontrivial.

Study notes: compared with older SoCs, the naming is cleaner and more domain-specific; the IRQ map and bias variant are key per-SoC facts to carry into any core-driver changes.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a64-r.c`
Special/R_PIO pinctrl driver for A64 low-power pins.

Important symbols/configuration: `sun50i_a64_r_pins[]` defines `PL0-PL12`; muxes include `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_pwm`, `s_cir_rx`; descriptor sets `.pin_base = PL_BASE` and `.irq_banks = 1`; probe uses `sunxi_pinctrl_init`; built-in registration via `builtin_platform_driver`.

Dependencies/integration: separate low-power controller matched by `"allwinner,sun50i-a64-r-pinctrl"`; depends on shared sunxi core and the special pin base offset.

Risks: no explicit bias or IRQ map overrides here, so behavior depends on core defaults; the `s_rsb`/`s_i2c` mux overlap is important for PMIC-facing board designs.

Study notes: this file follows the classic small R_PIO template and is simpler than later H6/A523 R blocks.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-a64.c`
Main A64 pinctrl driver covering general-purpose, storage, display, camera, EMAC, audio, and external interrupt capable pins.

Important symbols/configuration: `a64_pins[]` spans banks B-H; descriptor sets `.irq_banks = 3`; probe uses plain `sunxi_pinctrl_init`; compatible is `"allwinner,sun50i-a64-pinctrl"`.

Dependencies/integration: uses the common sunxi descriptor/macro layer; integrates with DT through built-in platform driver registration.

Risks: many pins expose both peripheral and EINT roles, so IRQ usability depends on mux state; unlike some newer SoCs, there is no explicit IRQ map, so bank numbering is assumed simpler; several pins carry SIM, AIF/I2S, NAND/MMC, CCIR, and EMAC overlaps that must match board wiring exactly.

Study notes: A64 keeps the older hand-authored-table style but with ARM64-era peripherals; comparing it with H5 shows close lineage but differing bank/IRQ topology.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h5.c`
H5 pinctrl driver, closely related to H3-class layouts but with runtime handling for a known broken DT interrupt description.

Important symbols/configuration: `sun50i_h5_pins[]` covers banks A/C/D/E/F/G; two descriptors exist, `sun50i_h5_pinctrl_data_broken` (`irq_banks = 2`) and normal `sun50i_h5_pinctrl_data` (`irq_banks = 3`), both with `.irq_read_needs_mux = true` and `.disable_strict_mode = true`; probe calls `platform_irq_count()` and branches on 2 vs 3 IRQs, warning on the broken DT case.

Dependencies/integration: shared sunxi core plus DT-compatible `"allwinner,sun50i-h5-pinctrl"`; runtime behavior depends on IRQ resources described in the device tree, not just the compatible.

Risks: unusual probe-time DT compatibility shim preserves old broken trees but complicates assumptions; returning `-EINVAL` for unexpected IRQ counts makes DT correctness mandatory outside the known 2/3 cases; permissive strict-mode disable again hints at overlapping mux constraints.

Study notes: this file is notable less for the table than for the compatibility workaround; it demonstrates how pinctrl drivers sometimes encode DT migration policy.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h6-r.c`
R_PIO pinctrl driver for H6, covering `PL` and `PM` banks.

Important symbols/configuration: `sun50i_h6_r_pins[]` exposes `s_rsb`, `s_i2c`, `s_uart`, `s_jtag`, `s_pwm`, `s_cir_rx`, `s_w1`, and `1wire`; descriptor sets `.pin_base = PL_BASE`, `.irq_banks = 2`, and `BIAS_VOLTAGE_PIO_POW_MODE_SEL`; probe uses `sunxi_pinctrl_init`.

Dependencies/integration: matched by `"allwinner,sun50i-h6-r-pinctrl"`; depends on core support for the newer `POW_MODE_SEL` bias register scheme.

Risks: mixed naming `s_w1` vs `1wire` reflects hardware/domain quirks and could confuse binding expectations; multi-bank R_PIO makes IRQ routing slightly more complex than earlier single-bank designs.

Study notes: H6 R_PIO is a transition point where bias-control variant changes from `*_CTL` to `*_SEL`.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h6.c`
Main H6 pinctrl driver with explicit IRQ bank remapping and newer bias-control variant.

Important symbols/configuration: `h6_pins[]` spans A/B/C/D/F/G/H; `h6_irq_bank_map[] = { 1, 5, 6, 7 }`; descriptor sets `.irq_banks = 4`, explicit `irq_bank_map`, `.irq_read_needs_mux = true`, and `BIAS_VOLTAGE_PIO_POW_MODE_SEL`; probe is a standard `sunxi_pinctrl_init`.

Dependencies/integration: common sunxi core plus DT compatible `"allwinner,sun50i-h6-pinctrl"`; function tables cover EMAC, CCIR, multiple TS inputs, CSI, DMIC, multiple I2S domains, HDMI CEC/DDC, SIM, and JTAG.

Risks: sparse IRQ bank map means physical GPIO banks and IRQ banks are not 1:1; some pins omit explicit gpio_in/gpio_out entries and only list alternate functions, so table conventions matter; many multimedia muxes overlap heavily on bank D/H.

Study notes: H6 introduces richer hierarchical audio naming (`h_i2s*`) and is a good reference for the newer bias-register layout.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h616-r.c`
Minimal H616 R_PIO driver.

Important symbols/configuration: `sun50i_h616_r_pins[]` only defines `PL0` and `PL1`, each with `gpio_in`, `gpio_out`, `s_rsb`, and `s_i2c`; descriptor sets `.pin_base = PL_BASE`; probe uses `sunxi_pinctrl_init`.

Dependencies/integration: matched by `"allwinner,sun50i-h616-r-pinctrl"` and depends on the shared core defaults for everything except pin list and base.

Risks: no IRQ bank count or bias override is provided, so any missing hardware capability or default mismatch would have to be handled in the core; the tiny table suggests only a very small exposed always-on pin subset.

Study notes: this is the sparsest driver in the set and a useful contrast with DT-generated approaches like A523 R.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun50i-h616.c`
Main H616 pinctrl driver with extensive bank coverage and explicit IRQ remapping.

Important symbols/configuration: `h616_pins[]` spans banks A/C/D/E/F/G/H/I and exposes EMAC0/EMAC1, NAND/MMC, LCD/LVDS, CSI, TS, multiple UART/I2C/I2S/SPI/PWM blocks, SIM, HDMI, IR, clock outputs, and DMIC; `h616_irq_bank_map[] = { 0, 2, 3, 4, 5, 6, 7, 8 }`; descriptor sets `.irq_read_needs_mux = true` and `BIAS_VOLTAGE_PIO_POW_MODE_CTL`.

Dependencies/integration: standard sunxi common-core init; compatible is `"allwinner,sun50i-h616-pinctrl"`.

Risks: the IRQ map skips bank 1, so consumers must not assume contiguous routing; comments note PA pins internally connected to AC200, which is important board-level context for EMAC1/I2C reuse; the large multifunction table is easy to regress via copy/paste edits.

Study notes: H616 is one of the densest hand-authored tables here; it mixes internal wiring notes, newer clock/debug functions, and dual-EMAC exposure.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sun55i-a523-r.c`
A523 R_PIO driver built from DT-derived bank metadata instead of a hard-coded per-pin function table.

Important symbols/configuration: `a523_r_nr_bank_pins` declares bank sizes for `PL` and `PM`; `a523_r_irq_bank_map[] = { 0, 1 }`; `a523_r_irq_bank_muxes` sets mux value `14` for both banks; `a523_r_pinctrl_data` sets `.irq_read_needs_mux = true`, `.io_bias_cfg_variant = BIAS_VOLTAGE_PIO_POW_MODE_SEL`, `.pin_base = PL_BASE`; probe calls `sunxi_pinctrl_dt_table_init(..., SUNXI_PINCTRL_NEW_REG_LAYOUT)`.

Dependencies/integration: depends on shared DT-table generation support in `pinctrl-sunxi-dt.o` instead of static `SUNXI_PIN(...)` arrays; matched by `"allwinner,sun55i-a523-r-pinctrl"`.

Risks: correctness now depends on DT-driven pin/function descriptions plus these compact bank metadata tables; mux value `14` is magic-number configuration and should stay aligned with core expectations; new-register-layout flag again changes register interpretation.

Study notes: this is the clearest example in the set of the newer data-driven approach, where the C file supplies only bank topology and controller quirks while DT provides the detailed pin inventory.
