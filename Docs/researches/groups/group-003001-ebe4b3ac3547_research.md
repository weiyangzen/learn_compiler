## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-sunrisepoint.c`
- Purpose: data-driven Intel Sunrisepoint PCH pinctrl/GPIO description for LP and H variants, then ACPI registration through `intel_pinctrl_probe_by_hid`.
- Important symbols: register-layout macros (`SPT_*_PAD_OWN`, `PADCFGLOCK`, `HOSTSW_OWN`, `GPI_IS`, `GPI_IE`), pin tables (`sptlp_pins`, `spth_pins`), mux groups/functions, community tables, and `intel_pinctrl_soc_data`.
- Dependencies/integration: relies on `pinctrl-intel.h` macros such as `INTEL_COMMUNITY_*`, `PIN_GROUP`, `FUNCTION`; ACPI HIDs `INT344B`, `INT3451`, `INT345D`; init via `subsys_initcall`.
- Risks/study notes: visible table anomalies look copy-paste-prone: `sptlp_uart2_pins`/`spth_uart2_pins` duplicate pin `71` and omit `70`; `sptlp_spi1_groups`/`spth_spi1_groups` point to `"spi0_grp"` instead of `"spi1_grp"`. LP uses compact community macros, while H uses explicit `intel_padgroup` arrays.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-tangier.c`
- Purpose: reusable Tangier pinctrl core implementing pinctrl, pinmux, pinconf, and probe logic around Tangier MMIO `BUFCFG` registers.
- Important symbols: `BUFCFG_*` bitfields, family helpers (`tng_get_family`, `tng_get_bufcfg`, `tng_update_bufcfg`), ops tables (`tng_pinctrl_ops`, `tng_pinmux_ops`, `tng_pinconf_ops`), and exported `devm_tng_pinctrl_probe`.
- Dependencies/integration: uses `struct tng_pinctrl`/`tng_family` from the header, Intel group/function descriptors, generic pinctrl core, and per-SoC `device_get_match_data()` payloads.
- Risks/study notes: group config getters assume all pins in a group share the first pin’s state; protected families fail with `-EBUSY`/`-ENOTSUPP`; repeated family lookup is linear; most register writes are serialized with `guard(raw_spinlock_irqsave)`.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-tangier.h`
- Purpose: shared Tangier private ABI for SoC data and the core implementation.
- Important symbols: `TNG_FAMILY_LEN`, `struct tng_family`, `TNG_FAMILY`/`TNG_FAMILY_PROTECTED`, `struct tng_pinctrl`, and `devm_tng_pinctrl_probe()`.
- Dependencies/integration: includes `pinctrl-intel.h` types and generic pinctrl types; consumed by Tangier SoC-specific drivers and `pinctrl-tangier.c`.
- Risks/study notes: `struct tng_pinctrl` mixes static SoC description pointers with runtime state (`pctldesc`, `pctldev`, lock), so callers must provide immutable tables but expect probe to duplicate mutable family storage.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-tigerlake.c`
- Purpose: Intel Tiger Lake PCH pinctrl/GPIO description tables for LP and H variants, with ACPI-based registration into the Intel common pinctrl driver.
- Important symbols: `TGL_*` register-layout macros, `tgllp_pins`/`tglh_pins`, community padgroups, `tgllp_soc_data`/`tglh_soc_data`, ACPI HIDs `INT34C5`, `INT34C6`, `INTC1055`.
- Dependencies/integration: depends on `pinctrl-intel.h`, ACPI matching, and `intel_pinctrl_probe_by_hid`; registered via `module_platform_driver`.
- Risks/study notes: this file is almost entirely topology data, so correctness depends on table accuracy; some padgroups intentionally use `INTEL_GPIO_BASE_NOMAP` for non-GPIO regions like HVCMOS/JTAG/SPI/vGPIO.

## `sources/bpf-next/drivers/pinctrl/mediatek/Kconfig`
- Purpose: Kconfig menu defining MediaTek/Airoha pinctrl cores, EINT support, and SoC-specific driver selection.
- Important symbols/configuration: shared backends `PINCTRL_MTK`, `PINCTRL_MTK_V2`, `PINCTRL_MTK_MOORE`, `PINCTRL_MTK_PARIS`, `PINCTRL_MTK_MTMIPS`, plus `EINT_MTK` and many SoC `PINCTRL_*` options.
- Dependencies/integration: encodes arch/OF gating and `select` chains into GPIO, pinmux, pinconf, IRQ domain, regmap MMIO, and EINT support; Makefile object selection mirrors these symbols.
- Risks/study notes: `EINT_MTK` defaults depend on which backend is enabled; indentation for `PINCTRL_MT8189` is inconsistent with surrounding entries, but semantics are still readable.

## `sources/bpf-next/drivers/pinctrl/mediatek/Makefile`
- Purpose: maps Kconfig symbols to core and SoC object files.
- Important symbols/configuration: shared objects (`mtk-eint.o`, `pinctrl-mtk-common*.o`, `pinctrl-moore.o`, `pinctrl-paris.o`) and all per-SoC drivers.
- Dependencies/integration: this is the build-time join point between Kconfig enablement and compilation.
- Risks/study notes: correctness here is mainly symbol/object alignment; `CONFIG_PINCTRL_MT8189` formatting is visibly misaligned but functionally equivalent.

## `sources/bpf-next/drivers/pinctrl/mediatek/mtk-eint.c`
- Purpose: reusable MediaTek external interrupt library that builds an IRQ domain, manages mask/wake/debounce state, and bridges pinctrl GPIOs into chained IRQ handling.
- Important symbols: generic register layout `mtk_generic_eint_regs`, exported debounce tables, IRQ chip callbacks, `mtk_eint_irq_handler`, suspend/resume helpers, `mtk_eint_set_debounce`, and `mtk_eint_do_init`.
- Dependencies/integration: depends on `mtk-eint.h`, GPIO chip IRQ locking, a host-provided `gpio_xlate` callback set, and a parent chained IRQ.
- Risks/study notes: `mtk_eint_irq_request_resources()` locks the GPIO as IRQ before `set_gpio_as_eint()` and does not visibly unwind on later failure; `pin_list[inst][index]` assumes per-instance pin indexes are dense enough for allocated array size; dual-edge support is software-emulated by flipping polarity and may be timing-sensitive.

## `sources/bpf-next/drivers/pinctrl/mediatek/mtk-eint.h`
- Purpose: public API and data model for the MediaTek EINT library, including no-op stubs when `CONFIG_EINT_MTK` is disabled.
- Important symbols: `struct mtk_eint_regs`, `mtk_eint_hw`, `mtk_eint_pin`, `mtk_eint_xt`, `mtk_eint`, exported debounce table declarations, and init/suspend/resume/debounce/lookup APIs.
- Dependencies/integration: consumers supply SoC hardware parameters plus GPIO translation callbacks; Moore/common drivers use this header directly.
- Risks/study notes: `struct mtk_eint` contains an unused-looking `int *dual_edge` alongside per-pin `dual_edge` flags in `struct mtk_eint_pin`, which suggests leftover or transitional state.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-airoha.c`
- Purpose: full pinctrl/pinmux/pinconf/gpio/IRQ driver for Airoha EN7581 and AN7583, implemented almost entirely as register/data tables plus generic helpers.
- Important symbols: large mux/conf register macro set, `airoha_pinctrl_func_group`, `airoha_pinctrl_conf`, per-SoC pin/group/function tables, GPIO/IRQ callbacks, and `airoha_pinctrl_probe`.
- Dependencies/integration: uses generic pinctrl helpers, `regmap`, a syscon lookup for `"airoha,en7581-chip-scu"`, DT compatibles, and GPIO IRQ domain support.
- Risks/study notes: several table entries deserve scrutiny, notably repeated bit mappings in some conf arrays and `phy4_led1`/`an7583_phy4_led1` using LED map value `2` instead of the expected `3` pattern. Function mux writes are split between `regmap` and `chip_scu`, so board bring-up depends on both address spaces being correct.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-moore.c`
- Purpose: generic MediaTek “Moore” backend for newer SoCs using generic DT pinctrl bindings, with integrated pinmux, pinconf, GPIO, and optional EINT support.
- Important symbols: custom pinconf params (`MTK_PIN_CONFIG_TDSEL`, `RDSEL`, `PU_ADV`, `PD_ADV`), mux/config ops, GPIO helpers, group/function builders, and `mtk_moore_pinctrl_probe`.
- Dependencies/integration: depends on `pinctrl-mtk-common-v2` hardware accessors, `mtk-eint`, generic pinctrl registration helpers, and SoC-provided `struct mtk_pin_soc`.
- Risks/study notes: `mtk_desc` is a mutable file-global descriptor rewritten during probe, so multiple instances would share state; `PIN_CONFIG_INPUT_ENABLE` ignores the return value of the optional IES write; group config getters require every pin in a group to report identical settings or return `-ENOTSUPP`.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-moore.h`
- Purpose: helper macros and declarations for SoC drivers using the Moore backend.
- Important symbols: `MTK_RANGE`, `MTK_PIN`, `PINCTRL_PIN_GROUP`, `PINCTRL_PIN_FUNCTION`, and `mtk_moore_pinctrl_probe`.
- Dependencies/integration: pulls in MediaTek EINT/common-v2 definitions and generic pinctrl headers; included by SoC-specific Moore drivers.
- Risks/study notes: these macros hide a fair amount of structure layout, especially `PINCTRL_PIN_GROUP(...).data = id##_funcs`, which is later interpreted as per-pin mux mode data by the core.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt2701.c`
- Purpose: MT2701/MT7623 legacy MediaTek pinctrl devdata file, mostly register mapping tables plus a few SoC-specific helper hooks.
- Important symbols: drive-strength group tables, `mt2701_spec_pupd`, IES/SMT tables, `mt2701_spec_pinmux_set`, `mt2701_spec_dir_set`, `mt2701_pinctrl_data`, and the OF matches for both `mt2701` and `mt7623`.
- Dependencies/integration: plugs into the legacy common probe `mtk_pctrl_common_probe`; reuses `debounce_time_mt2701` for EINT configuration.
- Risks/study notes: correctness is table-dominated and hard to validate locally; `mt2701_spec_pinmux_set()` only inspects `mode >> 3` to drive its special register bit, so it assumes a specific mux encoding beyond ordinary mode-field writes.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt2712.c`
- Purpose: MT2712 legacy MediaTek pinctrl devdata file with SoC-specific pull, IES/SMT, drive-strength, and EINT layout tables.
- Important symbols: `mt2712_spec_pupd`, `mt2712_smt_set`, `mt2712_ies_set`, drive group tables, `mt2712_pinctrl_data`, and OF match/probe registration.
- Dependencies/integration: uses the same legacy common probe path as MT2701 and shares `debounce_time_mt2701` for EINT debounce timing.
- Risks/study notes: another table-heavy file where subtle index/register mistakes are the main failure mode; visible EINT config (`ap_num = 229`) is larger than the pin table range shown here, so interrupt numbering is not simply “one IRQ per visible pin”.

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt6397.c`
- Purpose: minimal PMIC pinctrl driver for MT6397, delegating almost everything to the legacy common MediaTek pinctrl core using the parent MFD regmap.
- Important symbols: `MT6397_PIN_REG_BASE`, `mt6397_pinctrl_data`, `mt6397_pinctrl_probe`, and `builtin_platform_driver`.
- Dependencies/integration: depends on `struct mt6397_chip` from the parent MFD and `mtk_pctrl_init()` from the common MediaTek pinctrl code.
- Risks/study notes: explicitly marks IES/SMT unsupported, so only basic direction/pull/data/mux features should be expected; this is the simplest example in the set of a pure register-offset wrapper around the common core.
