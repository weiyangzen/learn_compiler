## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp135.c`
- Purpose: SoC-specific pin database and driver wrapper for STM32MP135. The file is almost entirely `stm32mp135_pins[]`, a static alternate-function table consumed by the shared STM32 pinctrl core.
- Important symbols: `STM32_PIN(...)` entries pair `PINCTRL_PIN(id, "PXn")` with numbered `STM32_FUNCTION()` mux selections; `stm32mp135_match_data` sets `.pins`, `.npins`, and `.secure_control = true`; `stm32mp135_pctrl_match[]` binds `"st,stm32mp135-pinctrl"`.
- Dependencies: relies on `pinctrl-stm32.h` for descriptor macros plus shared callbacks `stm32_pctl_probe`, `stm32_pinctrl_suspend`, and `stm32_pinctrl_resume`; Linux OF/platform infrastructure provides DT matching and driver registration.
- Integration role: this file does not implement mux logic itself. It supplies metadata to the generic STM32 pinctrl driver through `of_device_id.data`, then registers a built-in `platform_driver` at `arch_initcall()` time.
- Risks: correctness is data-driven, so any bad pin number, alternate-function index, or function string silently misdescribes hardware; `.secure_control = true` means common code will likely take a security-aware register path, so using the wrong compatible would matter.
- Study notes: unlike STM32MP157/257, this table has no package mask filtering and no separate Z-bank controller; pin IDs are descriptor-defined, not implied by dense array position.

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp157.c`
- Purpose: STM32MP157 pinctrl description file for both the main pin controller and the separate Z-bank controller.
- Important symbols: `stm32mp157_pins[]` and `stm32mp157_z_pins[]` use `STM32_PIN_PKG(...)`, so each pin carries package availability bits such as `STM32MP_PKG_AA|AC|AB|AD`; `stm32mp157_match_data` and `stm32mp157_z_match_data` feed two compatibles, `"st,stm32mp157-pinctrl"` and `"st,stm32mp157-z-pinctrl"`.
- Dependencies: same shared STM32 core as MP135; package gating and function decoding are delegated to logic in `pinctrl-stm32.h`/common code.
- Integration role: splits the SoC into two DT-addressable controllers, with the main bank using normal GPIO IDs and the Z bank using IDs `400+` (`PZ0`..`PZ7`). Registration is built-in via `arch_initcall()`.
- Risks: package masks are critical ABI-like data for board DTs; a wrong package bitmap can advertise impossible muxes. The main/Z split also means DT compatibles must target the correct controller block.
- Study notes: compared with MP135, this file adds package-awareness and pervasive `EVENTOUT` alternate function entries, but does not set extra match-data flags such as `secure_control`.

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp257.c`
- Purpose: STM32MP257 pinctrl description for a newer SoC generation, again split between a main controller and a Z-bank controller.
- Important symbols: `stm32mp257_pins[]` and `stm32mp257_z_pins[]` use `STM32_PIN_PKG(...)` with package bits `STM32MP_PKG_AI|AK|AL`; both match-data structs enable `.io_sync_control`, `.secure_control`, and `.rif_control`; `MODULE_DEVICE_TABLE(of, stm32mp257_pctrl_match)` exposes DT modaliases for module autoloading.
- Dependencies: uses the same shared STM32 pinctrl core, plus `<linux/module.h>` because this variant is registered with `module_platform_driver()` rather than `arch_initcall()`.
- Integration role: provides the mux catalog for newer peripherals visible in the strings here, including I3C, MDF/ADF, OCTOSPIM, PCIe sideband, and DCMIPP/PSSI combinations. The common probe path remains `stm32_pctl_probe`.
- Risks: the extra control flags imply tighter coupling to common-core support for synchronization, security, and RIF handling; package-specific entries and AI-only pins increase the chance of board/package mismatch.
- Study notes: this is the only STM32 file in the group built as a loadable module, with explicit `MODULE_AUTHOR`, `MODULE_DESCRIPTION`, and `MODULE_LICENSE`.

## `sources/bpf-next/drivers/pinctrl/sunplus/Kconfig`
- Purpose: Kconfig entry for the Sunplus SP7021 pinctrl/GPIO driver.
- Important configuration: `config PINCTRL_SPPCTL` is `tristate`, depends on `SOC_SP7021`, `OF`, and `HAS_IOMEM`, and selects the generic pinctrl/pinmux/pinconf helpers plus `GPIOLIB`.
- Dependencies: build is SoC-gated rather than generic vendor-gated, so this driver is intended only for SP7021-class systems.
- Integration role: exposes the driver to the kernel build and documents that one driver provides both pinctrl and GPIO functionality; the help text says the built module name is `sppinctrl`.
- Risks: because it force-selects several framework helpers, enablement assumes the driver fully conforms to those subsystem expectations.
- Study notes: the help text is the user-facing hint that GPIO is not a separate driver here.

## `sources/bpf-next/drivers/pinctrl/sunplus/Makefile`
- Purpose: Kbuild glue for the Sunplus pinctrl subtree.
- Important configuration: `obj-$(CONFIG_PINCTRL_SPPCTL) += sppinctrl.o` builds a composite object, and `sppinctrl-objs := sppctl.o sppctl_sp7021.o` splits generic runtime logic from SP7021-specific pin/function tables.
- Dependencies: `sppctl.o` depends on data symbols declared in `sppctl.h` and defined in `sppctl_sp7021.o`.
- Integration role: makes the driver a two-object unit under one config knob.
- Risks: table/layout mismatches between `sppctl.o` and `sppctl_sp7021.o` are link-time compatible but can still be runtime-invalid because the interface is raw extern data, not typed registration callbacks.
- Study notes: this partitioning mirrors the STM32 pattern conceptually: one file is behavior, another is SoC pin metadata.

## `sources/bpf-next/drivers/pinctrl/sunplus/sppctl.c`
- Purpose: main Sunplus SP7021 pinctrl/GPIO implementation. This file owns register programming, GPIO operations, DT parsing, group/function enumeration, and probe-time subsystem registration.
- Important symbols/configuration: `struct sppctl_gpio_chip` wraps MMIO bases plus `gpio_chip`; the `sppctl_*_readl/writel` helpers abstract FIRST, MASTER, OE, OUT, IN, inversion, and open-drain banks; `sppctl_func_set()` programs fully-pinmux routing while `sppctl_gmx_set()` handles grouped mux fields in MOON registers.
- GPIO and pinconf path: `sppctl_first_master_set()` switches a pin among mux, GPIO, and IOP modes; GPIO ops implement direction, get/set, inversion, and open-drain; `sppctl_pin_config_set()` also accepts custom packed flags such as `SPPCTL_PCTL_L_OUT`, `SPPCTL_PCTL_L_INV`, and the sentinel `SPPCTL_IOP_CONFIGS`.
- Pinctrl/pinmux path: `sppctl_get_function_*`, `sppctl_get_group_*`, and `sppctl_set_mux()` use the extern tables from `sppctl_sp7021.o`; `strict = true` prevents simultaneous GPIO/peripheral ownership; `sppctl_group_groups()` builds one unified group namespace of GPIO pins plus group-pinmux groups.
- DT integration: `sppctl_dt_node_to_map()` parses `sunplus,pins`, optional standard `function`/`groups`, and vendor property `sunplus,zerofunc`; `sppctl_probe()` maps named resources (`moon2`, `gpioxt`, `first`, `moon1`), creates the gpiochip, registers pinctrl, and adds the GPIO range for `"sunplus,sp7021-pctl"`.
- Risks: `sunplus,pins` validation checks the pin number but not `pin_func` before indexing `sppctl_list_funcs[pin_func]`, so malformed DT data can cause out-of-range table access. `sppctl_gpio_set_config()` ignores the argument value of `PIN_CONFIG_LEVEL` and always drives low via `direction_output(..., 0)`. The custom config flags only set inversion/open-drain bits; there is no symmetric visible clear path.
- Study notes: the comments are unusually valuable here because the hardware uses masked-write “MOON” registers and dual FIRST/MASTER classification, which is the core mental model for the whole driver.

## `sources/bpf-next/drivers/pinctrl/sunplus/sppctl.h`
- Purpose: shared internal header for the SP7021 driver, defining register layout constants, helper macros, enums, shared structs, and extern table contracts.
- Important symbols: register offsets such as `SPPCTL_GPIO_OFF_*`; masked-write helpers `SPPCTL_SET_MOON_REG_BIT` and `SPPCTL_CLR_MOON_REG_BIT`; table-construction macros `FNCE`, `FNCN`, and `EGRP`; sentinel `SPPCTL_IOP_CONFIGS`.
- Data model: enums `mux_first_reg`, `mux_master_reg`, and `pinmux_type` encode the driver’s three-way pin classification logic; `struct sppctl_pdata` is the main per-device state; `struct sppctl_func` and `struct sppctl_grp` describe function/group tables supplied externally.
- Dependencies: pulls in GPIO, pinctrl, spinlock, and kernel type headers; declares extern arrays like `sppctl_list_funcs[]`, `sppctl_gpio_list_s[]`, and `sppctl_pins_all[]`, which are required from the SoC-specific companion object.
- Integration role: this header is the ABI between generic runtime code in `sppctl.c` and the SP7021-specific static data file.
- Risks: several hardware-description fields are stored as `u8`, so the layout assumes register offsets, bit widths, and group values remain within that range. `SPPCTL_IOP_CONFIGS` is a raw magic value in the same space as other packed pin-config bytes.
- Study notes: the comments document the MOON register mask/control convention that explains why many writes in `sppctl.c` synthesize both a mask bit and a data bit.
