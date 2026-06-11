## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi.c`
- Purpose: core Allwinner sunXi pinctrl/gpio/irq driver implementation. It translates DT pin state nodes into pinctrl maps, programs mux/pull/drive registers, exposes GPIO operations, manages per-bank regulators, and creates a linear IRQ domain over banked PIO interrupt hardware.
- Important symbols/configuration: register address helpers (`sunxi_mux_reg`, `sunxi_data_reg`, `sunxi_dlevel_reg`, `sunxi_pull_reg`, `sunxi_bank_offset`), DT parsers (`sunxi_pctrl_parse_*`, `sunxi_pctrl_dt_node_to_map`), pinconf ops (`sunxi_pconf_*`), mux/gpio ops (`sunxi_pmx_*`, `sunxi_pinctrl_gpio_*`), IRQ chip/domain plumbing (`sunxi_pinctrl_irq_*`), debounce setup, and the top-level probe helper `sunxi_pinctrl_init_with_flags()`. Flags switch register layout, bank count, and power-mode register offset.
- Dependencies: Linux pinctrl/gpio/irqdomain/chained-irq/regulator/clk/device-tree APIs; `dt-bindings/pinctrl/sun4i-a10.h`; private layout/descriptor data from `pinctrl-sunxi.h`.
- Integration role: generic engine shared by SoC-specific sunXi descriptor tables. `sunxi_pinctrl_init_with_flags()` is the main entrypoint used by platform drivers to register pinctrl, gpiochip, and IRQ handling for a described controller.
- Risks: DT mapping code logs unsupported pins/functions and continues, so bad DT can degrade into partial configuration instead of failing hard. `sunxi_pmx_request()` error path calls `regulator_put(s_reg->regulator)` before assigning `s_reg->regulator`, which looks like a resource-handling bug. Register writes are mostly spinlock-protected, but some bias/debounce writes are not uniformly serialized.
- Study notes: the driver assumes one pin per pinctrl group; function/group state is synthesized at probe time from per-pin descriptors plus variant masks. GPIO IRQ mode is implemented by remuxing pins between GPIO input and IRQ function, with special handling for SoCs where IRQ reads require temporary mux changes.

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi.h`
- Purpose: shared ABI/header for sunXi pinctrl drivers, defining register layout constants, descriptor structures, helper macros for pin/function table declaration, and inline IRQ/group register calculators.
- Important symbols/configuration: bank base constants (`PA_BASE`..`PN_BASE`), layout sizes/offsets (`BANK_MEM_SIZE`, `D1_*`, IRQ register bases), controller flags (`SUNXI_PINCTRL_NEW_REG_LAYOUT`, `SUNXI_PINCTRL_ELEVEN_BANKS`, variant mask), bias-voltage mode enum, descriptor structs (`sunxi_desc_function`, `sunxi_desc_pin`, `sunxi_pinctrl_desc`), runtime state struct `sunxi_pinctrl`, and table-building macros (`SUNXI_PIN`, `SUNXI_FUNCTION`, `SUNXI_FUNCTION_IRQ_BANK`).
- Dependencies: kernel pinctrl types, `struct regulator`, `struct irq_domain`, and platform-device APIs indirectly through declarations.
- Integration role: SoC-specific source files populate `sunxi_pinctrl_desc` and use the macros to declare mux/function capabilities; the generic `.c` file consumes these descriptors and the inline register helpers.
- Risks: `struct sunxi_pinctrl` hardcodes `regulators[11]`, matching `SUNXI_PINCTRL_MAX_BANKS`; any descriptor/flag mismatch around bank numbering would be easy to get wrong. Inline register math is central to correctness, especially with remapped IRQ banks and Bank K’s special offset.
- Study notes: the header cleanly separates static SoC description from runtime state. `irq_bank_map` support shows some SoCs expose logical IRQ banks in a different hardware order.

## `sources/bpf-next/drivers/pinctrl/tegra/Kconfig`
- Purpose: Kconfig switches for Tegra pinctrl variants and the XUSB pad controller.
- Important symbols/configuration: base hidden `PINCTRL_TEGRA` selects `PINMUX` and `PINCONF`; per-SoC booleans (`PINCTRL_TEGRA20` ... `PINCTRL_TEGRA234`) select it; `PINCTRL_TEGRA_XUSB` is `def_bool y if ARCH_TEGRA` and additionally selects `GENERIC_PHY`.
- Dependencies: kernel Kconfig symbol graph, especially `ARCH_TEGRA`, pinctrl core, and PHY framework.
- Integration role: build-time gate controlling which Tegra drivers/objects are compiled and which subsystems are automatically enabled.
- Risks: variant symbols are plain `bool` without prompts here, so visibility depends on parent Kconfig context not shown in the prompt.
- Study notes: XUSB is treated as a pad/PHY controller adjacent to, but separate from, the generic Tegra pinmux family.

## `sources/bpf-next/drivers/pinctrl/tegra/Makefile`
- Purpose: maps Tegra Kconfig symbols to compiled objects.
- Important symbols/configuration: `pinctrl-tegra.o` is the shared core; each SoC data file builds conditionally; `pinctrl-tegra-xusb.o` is separate under `CONFIG_PINCTRL_TEGRA_XUSB`.
- Dependencies: Kbuild object aggregation; the SoC files depend on the shared Tegra core at link time.
- Integration role: encodes the “common core + per-SoC tables” architecture and keeps XUSB separate from the main mux driver.
- Risks: none in logic; correctness depends on Kconfig/object alignment.
- Study notes: this file confirms `pinctrl-tegra.c` is intended as the reusable backend for multiple SoC table files.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra-xusb.c`
- Purpose: Tegra124 legacy XUSB pad controller driver that combines pinctrl/pinmux/pinconf over XUSB lanes with PHY provider support for PCIe and SATA.
- Important symbols/configuration: SoC description structs (`tegra_xusb_padctl_soc`, `..._lane`, `..._function`), DT parser for `nvidia,function`, `nvidia,lanes`, and `nvidia,iddq`, lane mux writer `tegra_xusb_padctl_pinmux_set()`, IDDQ pinconf get/set, power sequencing helpers (`tegra_xusb_padctl_enable/disable`), PHY ops (`pcie_phy_ops`, `sata_phy_ops`), Tegra124 lane/function tables, and exported legacy probe/remove entrypoints.
- Dependencies: pinctrl core, pinctrl-utils helpers, reset controller, PHY framework, device tree, and register definitions from `dt-bindings/pinctrl/pinctrl-tegra-xusb.h`.
- Integration role: exposes XUSB lane muxing to DT pinctrl users and also publishes PHY handles via `of_phy_provider` so PCIe/SATA consumers can power up shared pad PLL hardware.
- Risks: `sata_phy_power_off()` uses `value |= ~XUSB_PADCTL_IOPHY_MISC_PAD_S0_CTL1_IDDQ_OVRD` and `...IDDQ`, which appears to set nearly every bit in the register rather than the intended bits only. The lane-function encoding depends on function index position inside each lane’s `funcs[]`, so table ordering is part of the ABI.
- Study notes: groups are synonymous with lanes/pins, always one pin per group. The driver is explicitly “legacy” for Tegra124 and avoids `of_device_get_match_data()` because matching is split from a newer driver not shown here.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra.c`
- Purpose: shared Tegra pinctrl backend implementing DT-to-map translation, mux selection, group-based pinconf, GPIO handoff, parked-bit clearing, suspend/resume register save-restore, and generic probe flow.
- Important symbols/configuration: register accessors (`pmx_readl`, `pmx_writel`), DT property map `cfg_params[]`, mux ops (`tegra_pinctrl_set_mux`), GPIO ownership transition (`tegra_pinctrl_gpio_request_enable` / `gpio_disable_free`), pinconf register resolver `tegra_pinconf_reg()`, group get/set logic, PM callbacks, and `tegra_pinctrl_probe()`.
- Dependencies: Linux pinctrl core, pinctrl-utils, DT parsing helpers, platform resources, PM framework; SoC-specific register metadata comes from `struct tegra_pinctrl_soc_data` and `struct tegra_pingroup`.
- Integration role: reusable engine consumed by SoC files like Tegra114/Tegra124; it turns static tables into a registered pinctrl device and optional GPIO range.
- Risks: `pin_config_get/set` for individual pins are intentionally unsupported, so all config is group-based. `cfg_params[]` maps `"nvidia,io-hv"` to `TEGRA_PINCONF_PARAM_RCV_SEL`, which is a notable alias that could confuse readers. Function selection assumes four mux slots per group (`funcs[4]`) and encodes the slot index directly into hardware.
- Study notes: Tegra separates mux/pull/tri-state/drive registers per group, and some parameters may live in either mux or drive registers depending on SoC flags. Backup buffer sizing sums memory resource sizes and stores raw register images for noirq suspend/resume.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra.h`
- Purpose: shared Tegra pinctrl ABI/header defining runtime structs, pinconf enums/packing, pingroup schema, and SoC descriptor schema.
- Important symbols/configuration: `struct tegra_pmx`, `struct tegra_pingroup_config`, `enum tegra_pinconf_param`, `TEGRA_PINCONF_PACK/UNPACK`, `struct tegra_function`, `struct tegra_pingroup`, and `struct tegra_pinctrl_soc_data`.
- Dependencies: kernel device/pinctrl types; the flexible array `pingroup_configs[]` uses `__counted_by`.
- Integration role: contract between the generic Tegra backend and per-SoC table files. The detailed `tegra_pingroup` bitfield/offset model is what lets the core stay table-driven.
- Risks: many fields use `-1` as “unsupported”; correct behavior depends on every SoC table populating those sentinels consistently. `funcs[4]` hardcodes a four-choice mux model into the data ABI.
- Study notes: the comments are strong documentation for how to interpret SoC tables. `sfsel_in_mux` is especially important because GPIO/SFIO ownership is mediated through the mux register on some chips.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra114.c`
- Purpose: Tegra114 static pinmux database plus minimal platform driver wrapper that hands the database to `tegra_pinctrl_probe()`.
- Important symbols/configuration: large pin ID namespace split into GPIO-first and non-GPIO pins, one-pin arrays for every pingroup, drive-group arrays, Tegra114-specific mux enum and function-name table, `PINGROUP`/`DRV_PINGROUP` macros that encode register offsets and supported bits, `tegra114_groups[]`, and `tegra114_pinctrl` SoC descriptor.
- Dependencies: shared Tegra core/header; platform driver and OF matching on `"nvidia,tegra114-pinmux"`.
- Integration role: pure data layer describing Tegra114 register layout, mux alternatives, and drive-group membership so the generic Tegra core can expose a working driver.
- Risks: this file is table-heavy and correctness depends on register constants and alternate-function ordering matching hardware exactly. Empty drive groups (`drive_dev3_pins`, `drive_cec_pins`, etc.) are notable and may indicate intentionally unsupported or placeholder drive domains.
- Study notes: GPIO-capable pins are deliberately numbered first to align with the GPIO driver. Drive groups are modeled as separate pinctrl groups with no mux register, which the generic core recognizes through `mux_reg = -1`.

## `sources/bpf-next/drivers/pinctrl/tegra/pinctrl-tegra124.c`
- Purpose: Tegra124 static pinmux/pad-control database, including standard pin groups, drive groups, and one MIPI pad-control group, plus the Tegra124 platform driver wrapper.
- Important symbols/configuration: expanded GPIO/non-GPIO pin namespace, per-group pin arrays, Tegra124-specific mux enum/function table, `PINGROUP`/`DRV_PINGROUP` plus `MIPI_PAD_CTRL_PINGROUP` for bank-2 MIPI control, `tegra124_groups[]`, and `tegra124_pinctrl`.
- Dependencies: shared Tegra core/header; OF compatible `"nvidia,tegra124-pinmux"`.
- Integration role: SoC-specific description consumed by `tegra_pinctrl_probe()`. It extends the generic model to cover an additional bank for MIPI pad control and newer peripheral mux options like DP, SATA, PE/PE0/PE1.
- Risks: like Tegra114, correctness is table-driven and fragile to enum/order/register mismatches. The MIPI pad-control group omits many config fields and relies on the generic core tolerating sparse capability descriptions.
- Study notes: Tegra124 broadens the function matrix and introduces dedicated pad-control muxing (`mipi_pad_ctrl_dsi_b`) as just another `tegra_pingroup`, showing the flexibility of the common table format.
