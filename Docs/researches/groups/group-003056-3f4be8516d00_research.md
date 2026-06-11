## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzg2l.c`
- **Purpose:** Main Renesas RZ/G2L-family pinctrl/GPIO driver core. The visible code covers muxing, pin configuration, GPIO operations, GPIO-to-IRQ mapping, suspend/resume state save/restore, and SoC-specific data tables for `r9a07g043/044`, `r9a08g045`, `r9a09g047/056/057`.
- **Important symbols/configuration:** Capability bits (`PIN_CFG_*`) are densely encoded into per-pin/per-port `u64` descriptors via `RZG2L_GPIO_PORT_*`, `RZG2L_SINGLE_PIN_PACK`, and `RZG2L_VARIABLE_PIN_CFG_PACK`. `struct rzg2l_hwcfg` carries register layout and electrical tables; `struct rzg2l_pinctrl_data` wires SoC-specific names, pin tables, callbacks, and custom pinconf params. `renesas,output-impedance` is a custom RZ/V2H binding.
- **Dependencies/integration:** Relies on Linux generic pinctrl/pinmux/pinconf helpers, GPIO chip + hierarchical IRQ infrastructure, DT bindings under `dt-bindings/pinctrl/renesas,*`, and platform clock/resource APIs. DT parsing dynamically creates generic pin groups/functions from `pinmux` arrays or per-pin config maps from `pins`.
- **Integration role:** This is the family template: SoC differences are expressed mostly as static tables/callbacks (`pwpr_pfc_lock_unlock`, `pmc_writeb`, `pin_to_oen_bit`, bias conversions). It also bridges electrical config state with runtime GPIO and wakeup/IRQ behavior.
- **Risks:** The file is highly table-driven, so wrong pin descriptors or `n_*` counts silently misroute register accesses. Variable-config ports and dedicated-pin caches add complexity. IRQ restore and suspend/resume ordering are hardware-sensitive. Some logic depends on name-based OEN mapping for newer SoCs, which is brittle if pin names change.
- **Study notes:** Follow the path `of match -> rzg2l_pinctrl_data -> rzg2l_pinctrl_register() -> DT-created groups/functions -> set_mux/pinconf/gpio`. The most important abstractions are the descriptor packing macros, `rzg2l_validate_pin()`, `rzg2l_pinctrl_pinconf_{get,set}()`, and the PM cache helpers.

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzn1.c`
- **Purpose:** Pin controller for RZ/N1 with explicit support for the hardware’s multi-level mux model, including special MDIO level-3 routing.
- **Important symbols/configuration:** `struct rzn1_pinctrl_regs` mirrors the register block; `RZN1_L1_*` macros define level-1 field positions; `rzn1_set_hw_pin_func()` translates the compounded software function numbering into level-1/2/3 register writes. `struct rzn1_pin_group` stores parsed DT groups as `(pins, pin_ids)`.
- **Dependencies/integration:** Uses DT `pinmux` data encoded as `<PIN_FUNC_ID CONFIG...>` and generic pinctrl/pinmux/pinconf interfaces. Hardware write-protection is handled by `rzn1_hw_set_lock()` using the physical `status_protect` address convention.
- **Integration role:** Unlike the RZG2L driver, this one builds its function/group database entirely from DT at probe time (`rzn1_pinctrl_probe_dt()`), then exposes generic pinctrl ops over that dynamic model.
- **Risks:** Concurrency is explicitly not protected inside `rzn1_set_hw_pin_func()`, assuming outer serialization. MDIO function conflicts only log warnings, so conflicting DT states may still proceed. The compounded function-number scheme is compact but easy to misuse if bindings or constants drift.
- **Study notes:** The critical path is `probe_dt -> parse_functions/groups -> set_mux -> rzn1_set_hw_pin_func()`. For pinconf, only pull, drive strength, and high-impedance are exposed in the visible code; all are stored in level-1 registers.

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzt2h.c`
- **Purpose:** Newer Renesas RZ/T2H-family pinctrl/GPIO driver, structurally similar to `pinctrl-rzg2l.c` but simplified around fixed per-port bitmaps and a different register map.
- **Important symbols/configuration:** Register macros (`P/PM/PMC/PFC/DRCTL/RSELP`) define two-region access; `RZT2H_GET_BASE()` selects normal vs safety register space. `rzt2h_drive_strength_ua[]` is the electrical table. `rzt2h_gpio_irq_map[]` hardcodes GPIO-to-parent IRQ routing.
- **Dependencies/integration:** Integrates generic pinctrl/pinmux/pinconf, GPIO hierarchical IRQs, DT `pinmux`, and named MMIO resources `"nsr"` and optional `"srs"`. The optional `"srs"` region enables “safety ports” and programs `RSELP`.
- **Integration role:** Provides mux, pinconf, GPIO, and optional interrupt-controller behavior for `r9a09g077` and `r9a09g087`, with SoC differences expressed only as per-port availability bitmaps in `struct rzt2h_pinctrl_data`.
- **Risks:** IRQ freeing looks suspicious in the visible code: `rzt2h_gpio_irq_domain_free()` indexes `used_irqs` with `hwirq - RZT2H_INTERRUPTS_START`, but `hwirq` is the GPIO line, while allocation uses the parent IRQ number. That mismatch can clear the wrong bitmap bit. Safety-port availability depends on presence of the optional `"srs"` resource, so DTS/resource mistakes can make valid pins reject as `-EINVAL`.
- **Study notes:** Compare this file against `pinctrl-rzg2l.c`: the DT mapping and generic pinctrl glue are similar, but electrical config is concentrated in one 64-bit `DRCTL` register per port and mux selection is simpler.

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl-rzv2m.c`
- **Purpose:** Pin controller/GPIO driver for RZ/V2M, again reusing the generic Renesas pattern but with a different register model and simpler capability encoding.
- **Important symbols/configuration:** Port pins use compact `u32` descriptors via `RZV2M_GPIO_PORT_PACK`; dedicated pins use `RZV2M_SINGLE_PIN_PACK`. Capability bits distinguish bias/drive/slew and voltage-drive groups (`PIN_CFG_GRP_*`). `rzv2m_writel_we()` is the key helper for registers with upper-half write-enable bits.
- **Dependencies/integration:** Uses generic pinctrl/pinmux/pinconf and gpiochip registration, DT `pinmux`, and a single MMIO resource + enabled clock. No IRQ-chip integration is visible here.
- **Integration role:** Exposes mux and basic electrical settings for both muxed GPIO ports and a small set of dedicated pins. Electrical behavior is data-driven from drive-strength tables keyed by group type.
- **Risks:** `rzv2m_pinctrl_pinconf_set()` mutates `bit *= 2` inside per-config handling; if multiple configs are applied in one call, later cases could observe an already-shifted bit unless the earlier case returns or no later bit-based case is used. Validation for GPIO pins is lighter than in `rzg2l`, and there is no suspend/resume handling in the visible file.
- **Study notes:** The useful mental model is “PFSEL chooses function, `DO/OE/IE` drive GPIO behavior, `PUPD/DRV/SR` handle electrical config.” Dedicated pins are treated as pseudo-port `22` with shared `DRV/SR` registers.

## `sources/bpf-next/drivers/pinctrl/renesas/pinctrl.c`
- **Purpose:** Generic SuperH/R-Car/R-Mobile pinctrl core (`sh-pfc`) that adapts SoC metadata (`sh_pfc_soc_info`) into Linux pinctrl, pinmux, pinconf, and optional GPIO-direction support.
- **Important symbols/configuration:** `struct sh_pfc_pinctrl` tracks pinctrl state plus per-pin runtime state (`gpio_enabled`, `mux_mark`). Core operations are `sh_pfc_func_set_mux()`, `sh_pfc_gpio_request_enable()/disable_free()`, and `sh_pfc_pinconf_{get,set}()`. Helper families cover drive-strength decoding and bias handling for R-Car and R-Mobile.
- **Dependencies/integration:** Consumes SoC description tables and callbacks from `sh_pfc.h`/SoC files (`groups`, `functions`, `pins`, `drive_regs`, `bias_regs`, `ops`). DT support converts `function`, `groups`, `pins`, and generic pinconf properties into pinctrl maps.
- **Integration role:** This is the reusable pinctrl backend for many Renesas/SuperH SoCs. SoC files supply declarative metadata; this file supplies the runtime policy, locking, mux/GPIO conflict handling, and generic pinconf plumbing.
- **Risks:** GPIO and mux ownership is mutually constrained: requesting GPIO while muxed or vice versa depends on `gpio_enabled`/`mux_mark` bookkeeping staying correct. Drive-strength conversion assumes a 24 mA full-scale model. DT mapping permits config-only nodes, but invalid combinations are rejected late.
- **Study notes:** Start from `sh_pfc_register_pinctrl()`, then read the three main interfaces separately: DT mapping, mux/GPIO ownership transitions, and pinconf helpers. Many SoC-specific behaviors are intentionally delegated through `pfc->info->ops`.

## `sources/bpf-next/drivers/pinctrl/renesas/sh_pfc.h`
- **Purpose:** Central ABI-style header for the `sh-pfc` family. It defines the metadata structures, helper macros, and SoC callback contracts used by `pinctrl.c` and SoC-specific pinmux description files.
- **Important symbols/configuration:** Core structs are `sh_pfc`, `sh_pfc_soc_info`, `sh_pfc_pin`, `sh_pfc_pin_group`, `sh_pfc_function`, and the various register-description structs (`pinmux_cfg_reg`, `pinmux_drive_reg`, `pinmux_bias_reg`, `pinmux_data_reg`). The macro layer (`PINMUX_CFG_REG*`, `PINMUX_DATA*`, `PORT_GP_*`, `PINMUX_GPIO_GP_ALL`, etc.) is the main DSL for describing SoC pin hardware.
- **Dependencies/integration:** Depends on generic pinconf constants and kernel helpers like `BUILD_BUG_ON_ZERO`, `GENMASK`, and compile-time array sizing. Numerous `extern` declarations expose SoC pinmux info objects defined elsewhere.
- **Integration role:** This header is the schema for the whole Renesas/SuperH pinctrl subsystem: SoC files instantiate these structs/macros; the generic core interprets them.
- **Risks:** The macro DSL is powerful but hard to audit. Many constructs rely on compile-time size tricks and enum-array alignment; mistakes can compile into very subtle register-description bugs. The header also encodes assumptions about GPIO numbering, GPSR/IPSR/MOD_SEL models, and bias register shapes.
- **Study notes:** Read this as a description language, not just declarations. The most valuable pieces are the `sh_pfc_soc_info` contract and the register-description macros, because they explain how SoC-specific pinmux tables are meant to be authored.

## `sources/bpf-next/drivers/pinctrl/samsung/Kconfig`
- **Purpose:** Kconfig surface for Samsung pinctrl drivers.
- **Important symbols/configuration:** `PINCTRL_SAMSUNG` is the internal common base selecting `GPIOLIB`, `PINMUX`, and `PINCONF`. User-visible entries are `PINCTRL_EXYNOS`, `PINCTRL_EXYNOS_ARM`, `PINCTRL_EXYNOS_ARM64`, and `PINCTRL_S3C64XX`.
- **Dependencies/integration:** `PINCTRL_EXYNOS` is gated by `ARCH_EXYNOS || ARCH_S5PV210 || (COMPILE_TEST && OF)` and conditionally selects the ARMv7 or ARM64 split backends. `PINCTRL_S3C64XX` has its own arch gate.
- **Integration role:** This file controls which Samsung pinctrl objects the build system includes and how the common Samsung layer fans out into architecture-specific implementations.
- **Risks:** The split between `PINCTRL_EXYNOS` and the ARM/ARM64 helper symbols means enablement bugs can come from unmet arch conditions rather than source-level errors.
- **Study notes:** Pair this with the Samsung `Makefile`: Kconfig defines symbol relationships, Makefile maps them to object files.

## `sources/bpf-next/drivers/pinctrl/samsung/Makefile`
- **Purpose:** Build wiring for Samsung pinctrl objects.
- **Important symbols/configuration:** `CONFIG_PINCTRL_SAMSUNG` builds `pinctrl-samsung.o`; `CONFIG_PINCTRL_EXYNOS*` and `CONFIG_PINCTRL_S3C64XX` add the SoC/arch-specific objects.
- **Dependencies/integration:** Directly mirrors the Kconfig symbols and determines which compilation units enter the kernel image.
- **Integration role:** Minimal but important linkage layer between configuration and implementation.
- **Risks:** Very low code risk; the only practical risk is divergence from Kconfig symbol intent if files or symbol names change elsewhere.
- **Study notes:** This is a good quick map of the Samsung driver decomposition: one common file plus Exynos common + arch split + S3C64XX-specific file.
