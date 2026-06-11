## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-denverton.c`
Purpose: Denverton SoC descriptor driver that supplies static pin tables, mux groups, communities, and ACPI/platform IDs to the shared Intel pinctrl core.

Important symbols/configuration: `DNV_*` register offsets feed `INTEL_COMMUNITY_GPPS`; `dnv_pins[]` enumerates 154 pads; muxable groups/functions are only `uart0/1/2` and `emmc`; two communities split North and South with variable GPP definitions. Integration role: binds via ACPI HID `INTC3000` or platform ID `denverton-pinctrl`, then calls `intel_pinctrl_probe_by_hid`; uses explicit `subsys_initcall`/`module_exit` rather than `module_platform_driver`. Dependencies: `pinctrl-intel.h` macros and exported PM ops. Risks/study notes: correctness is almost entirely in pin numbering and group/mode tables; `uart0` and `uart2` reuse pins `60/61` with different per-pin modes, so any table mistake causes silent mux conflicts.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-elkhartlake.c`
Purpose: Elkhart Lake PCH pinctrl descriptor split into multiple ACPI `_UID`-selected communities.

Important symbols/configuration: `EHL_*` offsets, `EHL_COMMUNITY`; six separate `ehl_community{0..5}_soc_data` blocks each with `.uid = "0"`..`"5"` and one community apiece; no mux groups/functions are defined here, only pad/community topology. Integration role: ACPI HID `INTC1020` maps to `ehl_soc_data_array`, and `intel_pinctrl_probe_by_uid` selects the correct per-UID dataset. Dependencies: shared Intel core plus ACPI UID matching. Risks/study notes: this file depends on firmware exposing the right `_UID`; because pins are numbered from zero inside each UID-specific block, readers need to treat each `soc_data` as a separate controller instance, not one global pin space.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-emmitsburg.c`
Purpose: Emmitsburg PCH descriptor defining a large static pad map and community layout for the shared Intel core.

Important symbols/configuration: `EBG_*` offsets; `ebg_pins[]` covers 262 pads across server-oriented groups including eSPI, SATA, NCSI, GBE, JTAG, NAC signals; five community GPP arrays are wired into `ebg_communities[]`; no mux/function tables. Integration role: ACPI HID `INTC1071`, probed through `intel_pinctrl_probe_by_hid`. Dependencies: `pinctrl-intel.h` community macros and PM ops. Risks/study notes: community numbering is non-sequential in local variable names (`community3/4/5` after `community1`), but BAR numbering in `ebg_communities[]` is sequential and is what matters; review should focus on pad ranges and base indices.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-geminilake.c`
Purpose: Gemini Lake SoC descriptor with multiple UID-scoped subcontrollers and explicit mux/function definitions.

Important symbols/configuration: `GLK_*` offsets use `INTEL_COMMUNITY_SIZE`, so the core synthesizes equal-sized pad groups; four `soc_data` blocks represent northwest/north/audio/scc UIDs `"1"`..`"4"`; mux groups/functions cover UART, PWM, I2C, SPI, SD/eMMC. Integration role: ACPI HID `INT3453` maps to a UID-indexed table handled by `intel_pinctrl_probe_by_uid`; manual `subsys_initcall` registration. Dependencies: shared Intel core for equal-size GPP construction. Risks/study notes: `glk_northwest_functions[]` uses names `"pmw0"`..`"pmw3"` while group names are `pwm*`; that looks like a likely typo in exported function names and is worth checking against bindings/users. Also `spi0b_grp` is grouped under `spi0` but not exposed as a separate function.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-icelake.c`
Purpose: Combined descriptor for Ice Lake-LP and Ice Lake-N PCH GPIO controllers.

Important symbols/configuration: separate register-offset families `ICL_LP_*` and `ICL_N_*`; `icllp_soc_data` includes mux/function tables for SPI/I2C/UART, while `icln_soc_data` only defines pins and communities; communities use explicit GPP tables with mixed GPIO-base policies (`MATCH`, `ZERO`, `NOMAP`). Integration role: ACPI HIDs `INT3455` and `INT34C3` both route through `intel_pinctrl_probe_by_hid`. Dependencies: shared Intel core, especially support for variable-size GPPs and non-mapped groups. Risks/study notes: LP and N variants differ materially in GPIO-base mapping and supported mux functions; any consumer assuming uniform ICL behavior would be wrong. Several pads have overloaded names indicating multifunction wiring, so pin identity here is descriptive, not a guarantee of enabled mux support.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel-platform.c`
Purpose: Generic Intel platform pinctrl driver that constructs `intel_pinctrl_soc_data` at probe time from firmware properties instead of hardcoded SoC tables.

Important symbols/configuration: `intel_platform_pinctrl_prepare_pins/group/community/soc_data()` read `intc-gpio-*` properties, allocate `pinctrl_pin_desc` and `intel_padgroup` arrays, normalize pin names by replacing `-` with `_`, and currently assume one community per device (`ncommunities = 1`). Integration role: ACPI HID `INTC105F` binds to `intel_platform_pinctrl_probe`, which then calls the common `intel_pinctrl_probe()`. Dependencies: device/fwnode property APIs and the shared Intel core. Risks/study notes: spec-version assumption is explicit and limiting; any future firmware exposing multiple communities via one node would not fit this code. Dynamic pin numbering is append-only by child-node order, so firmware child ordering is ABI-relevant.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel.c`
Purpose: Shared Intel pinctrl/GPIO core implementing pinctrl, pinmux, pinconf, GPIO, IRQ, suspend/resume, and optional PWM capability for many Intel SoC/PCH descriptor drivers.

Important symbols/configuration: register/bitfield definitions for `PADCFG0/1/2`, ownership, capability list, debounce, and PM state; exported helpers include `intel_pinctrl_probe*()`, group/function accessors, `intel_get_community()`, and `intel_gpio_add_pin_ranges()`. Probe flow maps each community BAR, derives features from `REVID` and `CAPLIST`, reads `PADBAR`, expands GPP metadata, registers pinctrl, then GPIO+IRQ. GPIO/IRQ path translates between pin and GPIO spaces, manages host ownership / ACPI mode / lock state, programs trigger mode in `PADCFG0`, and services shared interrupts by scanning all communities. PM path saves only in-use or direct-IRQ pads plus interrupt/host ownership state, then restores them on resume. Dependencies: Linux pinctrl/gpiolib/irq frameworks, ACPI UID matching, optional `PWM_LPSS`. Risks/study notes: behavior is heavily table-driven, so bad community/GPP metadata from descriptor files can break GPIO numbering, IRQ routing, or ownership checks. `capability_offset[]` is stack-allocated without visible zero-initialization before selective writes; although only the PWM entry is consumed and gated by `PINCTRL_FEATURE_PWM`, that coupling is subtle. Direct-IRQ save/restore logic is compensating for firmware bugs, so power-management behavior is a critical review area.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-intel.h`
Purpose: Public internal header defining the shared Intel pinctrl data model, feature flags, macros, and exported core APIs used by all Intel descriptor drivers.

Important symbols/configuration: `intel_pingroup`, `intel_function`, `intel_padgroup`, `intel_community`, `intel_pinctrl_soc_data`, and `intel_pinctrl`; GPIO base policy enum (`ZERO`, `NOMAP`, `MATCH`); feature bits such as `PINCTRL_FEATURE_DEBOUNCE`, `PINCTRL_FEATURE_PWM`, `PINCTRL_FEATURE_3BIT_PAD_OWN`; constructor macros `INTEL_GPP`, `INTEL_COMMUNITY_GPPS`, `INTEL_COMMUNITY_SIZE`, `PIN_GROUP`, and `FUNCTION`. Integration role: descriptor files populate static SoC data through these macros; the core mutates copies of `intel_community` at runtime with mapped register pointers and synthesized GPP state. Risks/study notes: `PIN_GROUP` uses `__builtin_choose_expr` to distinguish scalar mode from per-pin mode arrays, which is compact but non-obvious; mistakes in macro arguments can compile cleanly yet produce wrong runtime tables.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-jasperlake.c`
Purpose: Jasper Lake PCH descriptor supplying a single SoC-wide pin/community topology to the common Intel core.

Important symbols/configuration: `JSL_*` offsets; `jsl_pins[]` spans 233 pads across four communities; several GPPs use special GPIO bases, notably `SPI` and `HVCMOS` as `NOMAP`, and `GPP_G` as `ZERO`. No pinmux function tables are defined. Integration role: ACPI HID `INT34C8`, probed via `intel_pinctrl_probe_by_hid`. Dependencies: shared Intel community/GPP machinery and PM ops. Risks/study notes: duplicated semantic names like `MODEM_CLKREQ` appear in different groups, so consumers must key off pin numbers, not labels; GPIO-base overrides mean logical GPIO numbering is non-linear.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-lakefield.c`
Purpose: Lakefield PCH descriptor defining four communities with large static pin lists but no explicit mux/function tables.

Important symbols/configuration: `LKF_*` offsets; `lkf_pins[]` enumerates 267 pads grouped as EAST/NORTHWEST/WEST/SOUTHEAST; each community has explicit GPP ranges and GPIO bases. Integration role: ACPI HID `INT34C4`, routed through `intel_pinctrl_probe_by_hid`. Dependencies: common Intel core for GPIO/IRQ/pinctrl registration. Risks/study notes: many names encode subsystem wiring (`THC`, `ISH`, `AVS`, `MCSI`, `UFS`, panel control), making this mostly a topology description; absence of group/function tables means mux selection is not surfaced through this driver beyond raw GPIO/pad configuration.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-lewisburg.c`
Purpose: Lewisburg PCH descriptor using fixed-size community layout rather than explicit per-GPP community tables.

Important symbols/configuration: `LBG_*` offsets; `LBG_COMMUNITY` expands to `INTEL_COMMUNITY_SIZE(..., 24, 3, ...)`, so the core builds 24-pad groups with three PAD_OWN registers each; `lbg_pins[]` covers 247 pads across five communities. Integration role: ACPI HID `INT3536`, probed by `intel_pinctrl_probe_by_hid`. Dependencies: the common core’s equal-size padgroup synthesis. Risks/study notes: no functions/groups are declared, so this is pure pad/GPIO description. Community BAR numbers skip `2`, which is deliberate in the static list and worth preserving because BAR index, not array position, drives resource mapping.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-lynxpoint.c`
Purpose: Older Lynxpoint-specific Intel GPIO/pinctrl implementation with its own register model, not the newer `pinctrl-intel.c` MMIO core.

Important symbols/configuration: uses IO-port mapped bitmaps (`LP_ACPI_OWNED`, `LP_IRQ2IOXAPIC`, `LP_INT_STAT`, `LP_INT_ENABLE`) plus per-pin `LP_CONFIG1/2`; helper `lp_gpio_reg()` computes either bitmap-register or per-pin offsets; custom pinctrl/pinmux/pinconf/gpio/irq ops handle Lynxpoint semantics. Integration role: ACPI IDs `INT33C7`/`INT3437`, driver name `lp_gpio`; still reuses generic Intel group/function helpers and `intel_gpio_add_pin_ranges()`, but not `intel_pinctrl_probe()`. Dependencies: `pinctrl-intel.h` types, gpiolib irqchip helpers, ACPI. Risks/study notes: this code forcibly reconfigures pins into GPIO mode and warns on firmware bugs; ACPI ownership and IOxAPIC redirection are separate concepts and both matter. `lp_irq_mask()`/`lp_irq_unmask()` are empty because enable/disable do the real work, which is unusual but intentional.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-merrifield.c`
Purpose: Merrifield SoC pinctrl descriptor built on the separate Tangier-family core rather than the PCH-style Intel core.

Important symbols/configuration: `mrfld_pins[]` enumerate Tangier families; mux groups/functions expose `sdio`, `i2s2`, `spi5`, `uart0/1/2`, and `pwm0-3`; `mrfld_families[]` use `TNG_FAMILY` / `TNG_FAMILY_PROTECTED` to mark register families and protected ranges; `mrfld_soc_data` is `struct tng_pinctrl`. Integration role: ACPI HID `INTC1002`, probed by `devm_tng_pinctrl_probe`; imports namespace `PINCTRL_TANGIER`, not `PINCTRL_INTEL`. Dependencies: `pinctrl-tangier.h` and the Tangier core ABI. Risks/study notes: family layout is the key abstraction here, not Intel communities/GPPs. Protected families indicate access restrictions that downstream code must respect.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-meteorlake.c`
Purpose: Descriptor for Meteor Lake PCH variants, with separate tables for Meteor Lake-P and Meteor Lake-S.

Important symbols/configuration: two offset families `MTL_P_*` and `MTL_S_*`; `mtlp_soc_data` defines five communities across 289 pads, `mtls_soc_data` defines three communities across 148 pads; groups rely on explicit GPP/GPIO-base tables, including vGPIO banks and special JTAG/SPI groups. Integration role: ACPI IDs `INTC105E` and `INTC1083` both map to MTL-P data, `INTC1082` maps to MTL-S, all via `intel_pinctrl_probe_by_hid`. Dependencies: shared Intel core and PM ops. Risks/study notes: some pad labels reflect internal/virtual signals rather than external pins; descriptor correctness matters for GPIO numbering because the GPIO bases are sparse and large. Two HIDs mapping to the same P data suggests packaging/stepping differences handled entirely in firmware ID.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-meteorpoint.c`
Purpose: Meteor Point-S PCH descriptor for the common Intel core.

Important symbols/configuration: `MTP_*` offsets; `mtps_pins[]` spans 339 pads with five communities and mixed real/virtual groups (`vGPIO`, `DIR_ESPI`, `JTAG_CPU`, `SPI0`); explicit GPP tables assign large, sparse GPIO bases. Integration role: ACPI HID `INTC1084`, probed via `intel_pinctrl_probe_by_hid`. Dependencies: standard Intel community/GPP infrastructure and PM ops. Risks/study notes: many vGPIO and spare signals are firmware/platform-facing rather than user-facing GPIOs, so GPIO availability is intentionally not equivalent to “all pads.” Naming shows multiple clock loopback pads and duplicated protocol domains, which are easy places for board-description mismatches.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-moorefield.c`
Purpose: Moorefield SoC descriptor using the Tangier-family pinctrl core, similar in style to Merrifield.

Important symbols/configuration: `mofld_pins[]` enumerate family-organized pads; `mofld_families[]` map 15 Tangier register families with `TNG_FAMILY`; no explicit mux groups/functions are declared in this file, unlike Merrifield. Integration role: ACPI HID `INTC1003`, probed by `devm_tng_pinctrl_probe`; imports `PINCTRL_TANGIER`. Dependencies: `pinctrl-tangier.h` and the Tangier core. Risks/study notes: duplicate logical names across the PTI block and GPIO North block indicate reused signal sets in different family contexts; review should focus on family boundaries and pin ordering since that is the ABI this file contributes.
