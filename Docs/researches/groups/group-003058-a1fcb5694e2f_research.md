## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv1812h.c`
- Purpose: generated SoC-specific pin database and voltage-dependent electrical-characteristic tables for the CV1812H pinctrl driver.
- Important symbols: `enum CV1812H_POWER_DOMAIN`, `cv1812h_power_domain_desc`, `cv1812h_vddio_cfg_ops`, `cv1812h_pins`, `cv1812h_pin_data`, `cv1812h_pindata`, `cv1812h_pinctrl_ids`.
- Dependencies: relies on shared CV18xx core from `pinctrl-cv18xx.h`/`cv1800_*_ops`, generic probe `sophgo_pinctrl_probe`, and DT pin IDs from `dt-bindings/pinctrl/pinctrl-cv1812h.h`.
- Integration role: binds `"sophgo,cv1812h-pinctrl"` to the common Sophgo framework; the big `cv1812h_pin_data` table maps each pin to power domain, IO type, mux/conf register area, and offsets.
- Electrical behavior: `get_pull_up/down`, `get_oc_map`, and `get_schmitt_map` vary by `cv1800_pin_io_type` and by `power-source` state for dual-voltage pads.
- Risks: power-state-dependent helpers return `-EINVAL` if `psmap[domain]` is unset or inconsistent; table correctness is critical because all register offsets and mux limits are data-driven.
- Study notes: `CV1800_FUNC_PIN` entries omit pinconf registers for non-configurable/audio/ETH pads; `CV1800_GENERATE_PIN_MUX2` marks pads needing secondary mux programming.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv18xx.c`
- Purpose: shared CV18xx pinctrl/pinmux/pinconf implementation for CV1812H/SG2000/SG2002-style SoCs.
- Important symbols: `struct cv1800_priv`, `cv1800_cfg_ops`, exported `cv1800_pctrl_ops`, `cv1800_pmx_ops`, `cv1800_pconf_ops`, plus helpers for DT mux decoding and power-source tracking.
- Dependencies: uses the Sophgo common layer (`sophgo_pctrl_dt_node_to_map`, `sophgo_pmx_set_mux`, `sophgo_pconf_set/group_set`) and SoC pin metadata from `struct cv1800_pin`.
- Integration role: owns SoC-generic logic such as validating per-pin mux encodings, enforcing homogeneous groups, mapping pinconf fields to registers, and ioremapping named `"sys"` and `"rtc"` resources.
- Key behavior: `cv1800_dt_node_to_map_post()` requires `power-source` on each group and pins it to the group’s power domain; `cv1800_set_power_cfg()` rejects conflicting voltage assignments across groups sharing one domain.
- Pinconf model: supports pull up/down, drive strength in microamps, Schmitt threshold in microvolts, power source, slew rate, and bus hold, but explicitly rejects `IO_TYPE_ETH` and `IO_TYPE_AUDIO`.
- Risks: `compute_pinconf_config()` silently ignores `PIN_CONFIG_POWER_SOURCE` because power is fixed elsewhere; callers only get `-ENOTSUPP` from `sophgo_pconf_set()` if computation fails, so more specific errors may be lost at upper layers.
- Study notes: dual-mux pads require main mux to equal `mux2.pfunc` before a secondary mux value is accepted; debug output prints live register contents and BGA-position formatting.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-cv18xx.h`
- Purpose: shared type/macros header describing CV18xx pin metadata layout.
- Important symbols: `enum cv1800_pin_io_type`, `struct cv1800_pinmux`, `struct cv1800_pinmux2`, `struct cv1800_pinconf`, `struct cv1800_pin`, `PIN_POWER_STATE_1V8`, `PIN_POWER_STATE_3V3`.
- Dependencies: extends generic `struct sophgo_pin` from `pinctrl-sophgo.h`; consumers are the CV18xx core and generated SoC tables.
- Integration role: encodes how SoC tables declare mux registers, optional second mux registers, power domains, and per-pin IO type in `pin.flags`.
- Macro layer: `CV1800_FUNC_PIN`, `CV1800_GENERAL_PIN`, and `CV1800_GENERATE_PIN_MUX2` construct static initializers used heavily by generated files.
- Risks: correct interpretation depends on consistent flag packing with `CV1800_PIN_IO_TYPE`; `CV1800_GENERATE_PIN_MUX2` leaves `mux2.pfunc` unset in this header, so that field must be filled implicitly by layout/initialization assumptions elsewhere.
- Study notes: `cv1800_pin_io_type()` is the main accessor for flags; `CV1800_PINCONF_AREA_SYS` vs `RTC` determines which MMIO region the shared core uses.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2000.c`
- Purpose: generated SG2000-specific pinctrl description, structurally matching CV1812H.
- Important symbols: `enum SG2000_POWER_DOMAIN`, `sg2000_vddio_cfg_ops`, `sg2000_pins`, `sg2000_pin_data`, `sg2000_pindata`.
- Dependencies: same shared CV18xx core and generic Sophgo probe path as CV1812H; pin IDs come from `dt-bindings/pinctrl/pinctrl-sg2000.h`.
- Integration role: supplies the SG2000-compatible string and the pin/power-domain/register tables the shared core consumes.
- Electrical behavior: pull, output-current, and Schmitt mappings are the same shape and values as CV1812H in the visible code.
- Risks: behavior is almost entirely table-driven, so copy-generation mistakes would surface as bad mux/conf offsets rather than obvious logic bugs.
- Study notes: because the code is near-identical to `pinctrl-cv1812h.c`, diffing pin tables is the main way to find SG2000-specific hardware differences.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2002.c`
- Purpose: generated SG2002-specific pinctrl description for a smaller/different pinout than CV1812H/SG2000.
- Important symbols: `enum SG2002_POWER_DOMAIN`, `sg2002_vddio_cfg_ops`, `sg2002_pins`, `sg2002_pin_data`, `sg2002_pindata`.
- Dependencies: reuses `cv1800_cfg_ops` and shared Sophgo registration; pin IDs come from `dt-bindings/pinctrl/pinctrl-sg2002.h`.
- Integration role: maps SG2002 pads into five power domains, notably combining SD0/eMMC into `VDDIO_SD0_EMMC` and grouping USB/PLL/ETH into `VDD18A_USB_PLL_ETH`.
- Key behavior: voltage-dependent pull/drive/Schmitt lookup logic is the same as other CV18xx-family drivers, but fewer pins and different domain assignments change how `power-source` constraints apply.
- Risks: shared-domain coupling is tighter here; one DT group can lock a combined domain’s voltage and cause later groups on the same domain to fail validation.
- Study notes: compare `sg2002_pin_data` against CV1812H to see which pins are dropped and which domains were merged.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042-ops.c`
- Purpose: shared operational logic for SG2042-style pinctrl blocks with packed halfword registers.
- Important symbols: `struct sg2042_priv`, `sg2042_get_pin_reg`, `sg2042_set_pin_reg`, exported `sg2042_pctrl_ops`, `sg2042_pmx_ops`, `sg2042_pconf_ops`, `sg2042_cfg_ops`.
- Dependencies: uses `struct sg2042_pin` and pin flags from `pinctrl-sg2042.h`, plus the Sophgo common mux/pinconf wrappers.
- Integration role: abstracts the SG2042 register format where two pins can share one 32-bit register and one pin may live in the high 16 bits (`PIN_FLAG_WRITE_HIGH`).
- Pinconf behavior: supports bias disable/up/down, drive strength in microamps, and Schmitt enable; drive strength also controls `PIN_IO_OUTPUT_ENABLE` unless `PIN_FLAG_NO_OEX_EN` is set.
- Special flags: `PIN_FLAG_ONLY_ONE_PULL` switches between two-bit “single pull direction” encoding and separate up/down bits; `PIN_FLAG_NO_PINMUX` disables mux writes for strap/test pins.
- Risks: `PIN_CONFIG_INPUT_SCHMITT_ENABLE` only sets the bit and there is no visible way to clear it through pinconf; `compute_pinconf_config()` returns raw errors, but upper common layers may collapse them.
- Study notes: `sg2042_dt_get_pin_mux()` uses the upper 16 bits of DT `pinmux`; unlike CV18xx there is no group power-source enforcement here.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042.c`
- Purpose: SG2042 SoC-specific pin list, electrical tables, and platform-driver binding.
- Important symbols: `sg2042_get_pull_up/down`, `sg2042_oc_map`, `sg2042_vddio_cfg_ops`, `sg2042_pins`, `sg2042_pin_data`, `sg2042_pindata`.
- Dependencies: plugs into shared SG2042 ops from `pinctrl-sg2042.h` and generic `sophgo_pinctrl_probe`.
- Integration role: defines a very large pin namespace spanning LPC, PCIe sideband, SPI flash, eMMC/SDIO, RGMII, PWM/FAN, I2C/UART/SPI/JTAG/GPIO, and boot/test straps.
- Key data model: `sg2042_pin_data` assigns each pin a register offset plus per-pin flags controlling high/low halfword placement, mux suppression, output-enable suppression, and pull-encoding style.
- Electrical behavior: fixed pull values and a 16-step drive-strength map are global rather than power-domain-dependent.
- Risks: strap/test pins are exposed through the same infrastructure but marked `NO_PINMUX`/`NO_OEX_EN`; misuse from DT pinconf could still alter pull/other bits on sensitive pins.
- Study notes: many adjacent pins share the same `offset`; the low-vs-high-half selection is entirely flag-driven, so understanding paired entries is essential.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2042.h`
- Purpose: SG2042-specific metadata header for the shared ops/data tables.
- Important symbols: `PIN_FLAG_WRITE_HIGH`, `PIN_FLAG_ONLY_ONE_PULL`, `PIN_FLAG_NO_PINMUX`, `PIN_FLAG_NO_OEX_EN`, `struct sg2042_pin`, `SG2042_GENERAL_PIN`.
- Dependencies: builds on `struct sophgo_pin` from `pinctrl-sophgo.h`; consumed by `pinctrl-sg2042.c`, `pinctrl-sg2044.c`, and `pinctrl-sg2042-ops.c`.
- Integration role: keeps the SG2042 family simple: each pin is just a generic Sophgo pin plus a register offset, with behavior controlled by flags.
- Risks: `PIN_FLAG_IS_ETH` is defined but unused in the visible code, which suggests either reserved future use or dead metadata.
- Study notes: `sophgo_to_sg2042_pin()` is the core cast used by SG2042 ops; no power-domain state is stored here.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sg2044.c`
- Purpose: SG2044 SoC-specific data file reusing SG2042 operational logic.
- Important symbols: `sg2044_get_pull_up/down`, `sg2044_oc_map`, `sg2044_vddio_cfg_ops`, `sg2044_pins`, `sg2044_pin_data`, `sg2044_pindata`.
- Dependencies: depends on `sg2042_cfg_ops`/`sg2042_*_ops` and the SG2042 pin metadata header; DT IDs come from `dt-bindings/pinctrl/pinctrl-sg2044.h`.
- Integration role: adapts the SG2042 register model to a different pin set and different fixed electrical characteristics, including more PCIe/JTAG/DDR clock pins.
- Key differences from SG2042: different pull and drive-current tables, different pin inventory, and many pins use `PIN_FLAG_DEFAULT` rather than `ONLY_ONE_PULL`.
- Risks: because it reuses SG2042 ops wholesale, any semantic mismatch in register encoding between SG2042 and SG2044 would be hard to spot and would live in the data tables.
- Study notes: SG2044 also exposes strap/test pins with `NO_PINMUX` and `NO_OEX_EN`; compare its flag patterns with SG2042 to understand which pins use the alternative pull encoding.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sophgo-common.c`
- Purpose: generic Sophgo pinctrl glue layer shared by CV18xx and SG2042-family drivers.
- Important symbols: `sophgo_get_pin`, `sophgo_pctrl_dt_node_to_map`, `sophgo_pmx_set_mux`, `sophgo_pconf_set`, `sophgo_pconf_group_set`, `sophgo_pinctrl_probe`, plus conversion helpers for pull/OC/Schmitt maps.
- Dependencies: expects SoC-specific `sophgo_cfg_ops`, `sophgo_vddio_cfg_ops`, and a sorted `pindata` array usable by `bsearch()`.
- Integration role: handles DT parsing of child groups under a function node, dynamic creation of generic pinctrl groups/functions, common locking, and generic translation from physical values to register indices.
- DT behavior: per child node it reads `pinmux` cells, resolves pins with `sophgo_get_pin()`, runs SoC validators, optionally parses generic pinconf, then registers a mux group and optional configs group.
- Risks: `sophgo_pconf_group_set()` ignores return values from `sophgo_pin_set_config()` inside the loop, so later write failures would be dropped; `sophgo_pconf_set()` converts any compute failure into `-ENOTSUPP`, losing finer error detail.
- More risks: `bsearch()` only works if `pindata` is sorted by `pin.id`; that invariant is not checked here.
- Study notes: conversion helpers are deliberately generic: drive-strength uses first map entry `>= target`, Schmitt requires exact match, and typical pull values are delegated entirely to SoC tables.

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sophgo.h`
- Purpose: public interface/header for the Sophgo pinctrl framework.
- Important symbols: `struct sophgo_pin`, `struct sophgo_pin_mux_config`, `struct sophgo_cfg_ops`, `struct sophgo_vddio_cfg_ops`, `struct sophgo_pinctrl_data`, `struct sophgo_pinctrl`.
- Dependencies: generic Linux pinctrl/device/platform headers plus local pinctrl core headers.
- Integration role: defines the contract between the common layer and SoC backends: init hooks, validation hooks, pinconf computation/write hooks, mux write hook, and voltage/electrical lookup hooks.
- Data model: `sophgo_pinctrl_data` packages all SoC-specific tables and callback vtables used during probe and runtime.
- Risks: `pdnames`, `npds`, and `vddio_ops` are optional only by convention; visible consumers assume some entries exist when power-source or debug descriptions are used.
- Study notes: `struct sophgo_pin` is intentionally tiny so SoC-specific pin structs can be binary-searched/cast from the common layer.

## `sources/bpf-next/drivers/pinctrl/spacemit/Kconfig`
- Purpose: Kconfig entry for the SpacemiT K1/K3 pinctrl driver.
- Important symbols/config: `PINCTRL_SPACEMIT_K1`, dependencies on `ARCH_SPACEMIT || COMPILE_TEST` and `OF`, selects generic pinctrl helper subsystems.
- Integration role: turns on compilation of `pinctrl-k1.o`, default-enabled on `ARCH_SPACEMIT`.
- Risks: help text says module name `pinctrl-k1`, but the driver file uses `builtin_platform_driver`, so built-as-module expectations should be checked against surrounding Kbuild context.
- Study notes: comment says “Sophgo SoC PINCTRL drivers” even though this directory/file is SpacemiT-specific, likely copied boilerplate.

## `sources/bpf-next/drivers/pinctrl/spacemit/Makefile`
- Purpose: wires the SpacemiT pinctrl object into Kbuild.
- Important symbols/config: `obj-$(CONFIG_PINCTRL_SPACEMIT_K1) += pinctrl-k1.o`.
- Integration role: single-driver directory; enabling the Kconfig symbol builds the entire implementation in `pinctrl-k1.c`.
- Risks: none visible beyond the Kconfig/build-mode mismatch noted above.
- Study notes: no split common/object layering here; all logic and SoC tables live in one translation unit.

## `sources/bpf-next/drivers/pinctrl/spacemit/pinctrl-k1.c`
- Purpose: combined pinctrl/pinmux/pinconf driver for SpacemiT K1 and K3 SoCs, including register layout, DT parsing, electrical mapping, and large SoC pin tables.
- Important symbols: `struct spacemit_pinctrl`, `struct spacemit_pinctrl_data`, `spacemit_k1_pin_to_offset`, `spacemit_k3_pin_to_offset`, `spacemit_pctrl_dt_node_to_map`, `spacemit_pmx_set_mux`, `spacemit_pinconf_generate_config`, `spacemit_pinctrl_probe`, `k1_pinctrl_data`, `k3_pinctrl_data`.
- Dependencies: uses generic pinctrl helpers, `syscon_regmap_lookup_by_phandle` for APBC-protected IO-voltage switching, and metadata macros/types from `pinctrl-k1.h`.
- Integration role: supports both K1 and K3 by swapping per-SoC pin descriptors, pin-to-register mapping functions, power-domain-offset mapping, and drive-strength tables from OF match data.
- DT behavior: `pinmux` encodes pin in upper 16 bits and mux in lower 16; external-voltage pads require a valid `power-source` when group configuration needs drive-strength translation.
- Key electrical logic: `spacemit_pinconf_generate_config()` merges pull, strong pull, drive, Schmitt, slew, and optional power-source; for `IO_TYPE_EXTERNAL` it resolves 1.8 V vs 3.3 V and programs protected IO power-domain registers.
- Risks: pin lookup is linear over all pins, unlike Sophgo’s binary search; `spacemit_pinconf_get()` only supports `PIN_CONFIG_SLEW_RATE`; `if (!pin)` checks use pin number zero as failure in some paths, which is unsafe because pin 0 is valid.
- More risks: conflict detection between drive strength and slew rate is partial and prints with `pr_err()` rather than device-scoped logging; write path overwrites all non-mux configuration bits from generated value rather than masked updates.
- Study notes: K1 and K3 differ materially in pin-to-offset arithmetic and drive-strength encoding; the large static pin tables are the authoritative ABI between logical pin IDs and hardware banks.

## `sources/bpf-next/drivers/pinctrl/spacemit/pinctrl-k1.h`
- Purpose: metadata header for the SpacemiT K1/K3 driver.
- Important symbols: `enum spacemit_pin_io_type`, `PIN_POWER_STATE_1V8`, `PIN_POWER_STATE_3V3`, `K1_PIN_IO_TYPE`, `K1_FUNC_PIN`.
- Dependencies: consumed only by `pinctrl-k1.c` in the visible subset.
- Integration role: encodes per-pin IO-voltage capability in `flags` and provides compact initializers for the large static pin tables.
- Risks: despite the `K1_` naming, the same macros/types are reused for K3, so the naming is historical rather than SoC-exclusive.
- Study notes: `gpiofunc` is stored per pin and later used by `gpio_request_enable` to force GPIO mux mode.

## `sources/bpf-next/drivers/pinctrl/spear/Kconfig`
- Purpose: Kconfig menu for ST SPEAr pinctrl and PLGPIO support.
- Important symbols/config: `PINCTRL_SPEAR`, `PINCTRL_SPEAR3XX`, SoC-specific symbols like `PINCTRL_SPEAR300/310/320/1310/1340`, and `PINCTRL_SPEAR_PLGPIO`.
- Dependencies: gated by `PLAT_SPEAR`; suboptions depend on specific SPEAr machine symbols and often select `PINCTRL_SPEAR_PLGPIO`.
- Integration role: separates the generic SPEAr pinmux core from SoC pin tables and the PLGPIO controller.
- Risks: legacy platform-style dependencies mean this code is only visible on older SPEAr configs.
- Study notes: `PINCTRL_SPEAR` only selects `PINMUX`, not generic pinconf helpers, matching the visible core’s mux-focused design.

## `sources/bpf-next/drivers/pinctrl/spear/Makefile`
- Purpose: Kbuild wiring for SPEAr pinctrl sources.
- Important symbols/config: always builds `pinctrl-spear.o`; conditionally adds PLGPIO and SoC-specific table files.
- Integration role: the core pinmux helper is mandatory within the directory, while specific SoC descriptions and GPIO block support are feature-gated.
- Study notes: this split matches the architecture in `pinctrl-spear.c`/`.h`, where SoC data is passed into a common probe.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-plgpio.c`
- Purpose: GPIO controller plus IRQ handling for SPEAr PLGPIO hardware, integrated with pinctrl GPIO requests.
- Important symbols: `struct plgpio`, `plgpio_direction_input/output`, `plgpio_request/free`, IRQ helpers, `spear310_p2o/o2p`, `plgpio_probe_dt`, `plgpio_suspend/resume`.
- Dependencies: uses `regmap` instead of raw MMIO, optional clock control, GPIO core, irqchip helpers, and `pinctrl_gpio_request/free`.
- Integration role: exposes a GPIO chip for SPEAr platforms where GPIO lines are multiplexed and sometimes irregularly mapped to register bits; can act as an IRQ domain too.
- Special behavior: `p2o/o2p` remapping handles SPEAr310’s sparse/nonlinear bit layout; `p2o_regs` says which register classes need that translation.
- Risks: enable/disable bit semantics are inverted in places and depend entirely on hardware convention; the macro `REG_OFFSET(... sizeof(int *))` bakes register stride assumptions into pointer-size-derived arithmetic.
- More risks: request/free use transformed offsets in some paths and logical offsets in others, so callers must rely on the code’s exact pairing; suspend/resume preserves only listed registers.
- Study notes: IRQ support can be edge-triggered if `eit` exists, otherwise only level-high is accepted; clear-on-read/clear-on-write behavior is encoded by writing `~pending` to `mis`.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear.c`
- Purpose: generic SPEAr pinmux core that applies SoC-specific mux tables and optionally configures platform pinmux modes.
- Important symbols: `muxregs_endisable`, `set_mode`, `pmx_init_addr`, `pmx_init_gpio_pingroup_addr`, `spear_pinctrl_ops`, `spear_pinmux_ops`, `spear_pinctrl_probe`.
- Dependencies: consumes machine data structures from `pinctrl-spear.h`, uses regmap-backed register access, and generic pinctrl/pinmux core APIs.
- Integration role: provides the reusable runtime for individual SPEAr SoC files to register groups, functions, modemux tables, GPIO pin groups, and optional global mode registers.
- DT behavior: child nodes specify `st,function` plus string list `st,pins`; the core emits only mux-group maps, with no generic pinconf handling.
- GPIO integration: `gpio_request_enable` and `gpio_disable_free` can toggle extra mux registers for GPIO-capable groups, plus optional machine-specific callbacks.
- Risks: `spear_pinctrl_endisable()` ignores the `function` argument and only uses group/mode data; this is valid if group metadata is authoritative but makes function/group mismatches invisible here.
- Study notes: the model is older than the Sophgo/SpacemiT drivers: everything is predefined in C tables and DT only picks among named groups/functions.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear.h`
- Purpose: shared SPEAr pinmux data-model header.
- Important symbols: `struct spear_pmx_mode`, `struct spear_muxreg`, `struct spear_gpio_pingroup`, `struct spear_modemux`, `struct spear_pingroup`, `struct spear_function`, `struct spear_pinctrl_machdata`, `struct spear_pmx`.
- Dependencies: used by `pinctrl-spear.c` and SoC-specific SPEAr pin table sources.
- Integration role: describes the table-driven mux architecture: groups contain pins plus one or more `modemux` entries, each mapping supported SoC modes to register writes.
- Macro layer: `DEFINE_MUXREG`, `DEFINE_2_MUXREG`, and `GPIO_PINGROUP` help build static mux tables; `SPEAR_PIN_0_TO_101` and `SPEAR_PIN_102_TO_245` are reusable pin descriptor blocks.
- Risks: many fields are mutable pointers rather than `const`, so table data can be patched at init time via `pmx_init_addr`; that flexibility also means accidental mutation is possible.
- Study notes: `pmx_readl`/`pmx_writel` wrap regmap and are the only low-level accessors the core uses.
