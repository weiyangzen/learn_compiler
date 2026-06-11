## `sources/bpf-next/drivers/pinctrl/pinctrl-upboard.c`
- Purpose: pinctrl/pinmux + GPIO-forwarder driver for UP board FPGA-backed header pins, with per-board data for UP and UP2 variants and DMI-based default mappings.
- Important symbols: `struct upboard_pinctrl`, `struct upboard_pinctrl_data`, `struct upboard_pingroup`; `upboard_pinctrl_set_mux()` applies either FPGA “function” mode or GPIO enable+direction per pin; `upboard_pinctrl_probe()` selects pin tables from `fpga->fpga_data->type`, allocates `regmap_field`s for function/enable/direction bits, registers pinctrl, mappings, and a sparse forwarded gpiochip.
- Configuration/data model: large static pin/group/function tables encode header pin numbering, muxable pins, per-group pin modes, and default device mappings like `pinctrl_map_apl01`. `UPBOARD_PINGROUP()` supports either one mode for all pins or a per-pin mode array.
- Dependencies: Linux pinctrl core/generic helpers, regmap fields, UP board FPGA MFD definitions (`upboard-fpga.h`), GPIO forwarder framework, DMI matching. Uses `devm_pinctrl_register_and_init()`, `pinmux_generic_add_function()`, `pinctrl_generic_add_group()`.
- Integration role: bridges logical Linux pinctrl/GPIO consumers to FPGA-controlled mux bits and external GPIO descriptors (`gpiod_get_index(dev, "external", pin, 0)`), exposing only header pins through a sparse range.
- Risks: default DMI map references `"ssp0_grp"` / `"ssp0"` but this file only defines `"spi2_grp"` / `"spi2"` for UP data, which looks inconsistent and may break default pin selection unless another layer aliases it. Error handling is generally solid, but mux semantics depend on `drv_data`-supplied `reg_field`s being correct for specific pins.
- Study notes: good example of a mixed-function pinctrl where “function mode” is not universal per pin; some groups force GPIO direction instead of a dedicated hardware mux state.

## `sources/bpf-next/drivers/pinctrl/pinctrl-utils.c`
- Purpose: shared helper routines for drivers that build `struct pinctrl_map` and config arrays dynamically, especially DT-driven map generation.
- Important symbols: `pinctrl_utils_reserve_map()`, `pinctrl_utils_add_map_mux()`, `pinctrl_utils_add_map_configs()`, `pinctrl_utils_add_config()`, `pinctrl_utils_free_map()`.
- Behavior: reservation helpers grow arrays with `krealloc_array()`/`krealloc()`, zero new slots, duplicate config arrays with `kmemdup_array()`, and free only config payloads for config map entries.
- Dependencies: pinctrl core types, kernel allocators, device logging through `pctldev->dev`.
- Integration role: used by drivers that translate firmware/DT nodes into mux/config maps; pairs naturally with `pinconf_generic_dt_node_to_map_*` style helpers.
- Risks: functions assume caller tracks `reserved_maps`/`num_maps` correctly; `WARN_ON(*num_maps == *reserved_maps)` guards logic but still returns `-ENOSPC`. `pctldev` is only used for diagnostics, not synchronization.
- Study notes: utility code is intentionally minimal and ABI-stable; ownership model is “caller builds map, caller later passes to `pinctrl_utils_free_map()`”.

## `sources/bpf-next/drivers/pinctrl/pinctrl-utils.h`
- Purpose: public local header for the dynamic pinctrl map/config helpers implemented in `pinctrl-utils.c`.
- Important symbols: prototypes for reserve/add/free helpers and forward declarations for `struct pinctrl_dev` / `struct pinctrl_map`.
- Dependencies: includes `<linux/pinctrl/machine.h>` for `enum pinctrl_map_type`.
- Integration role: lightweight contract reused by several pinctrl drivers in this directory.
- Risks: none in isolation; correctness depends on caller using matching allocation/free lifecycle.
- Study notes: narrow API surface indicates these helpers are intended as convenience glue, not a full subsystem abstraction.

## `sources/bpf-next/drivers/pinctrl/pinctrl-xway.c`
- Purpose: monolithic pinctrl/pinconf/gpio driver for multiple Lantiq XWAY SoC families (ASE, Danube, xRX100/200/300), with large static mux databases and register-level GPIO/pull/open-drain handling.
- Important symbols: `enum xway_mux`, per-family `*_mfp`, `*_grps`, `*_funcs`, `struct pinctrl_xway_soc`; `xway_mux_apply()` writes ALT0/ALT1 mux bits; `xway_pinconf_get/set()` manipulate open-drain, pull, direction registers; `pinmux_xway_probe()` selects family data from OF match and registers via `ltq_pinctrl_register()`.
- Configuration/data model: each SoC variant declares per-pin 4-way mux options through `MFP_XWAY()`, then named groups and functions. `xway_info` is a shared mutable `ltq_pinmux_info` populated at probe time.
- Dependencies: Lantiq-specific support (`pinctrl-lantiq.h`, `lantiq_soc.h`, `ltq_r32/ltq_w32_mask`, `ltq_pinctrl_register()`, `ltq_eiu_get_irq()`), gpiolib, OF matching.
- Integration role: provides both pinctrl and standalone GPIO service; also maps GPIOs to external interrupt numbers based on variant-specific `exin` tables.
- Risks: `xway_info`, `xway_chip`, and `xway_pctrl_desc` are file-static mutable singletons, so multi-instance assumptions are weak. Register layout handling for port 3 is special-cased throughout; mistakes there would silently misconfigure pads. Data tables are extensive and easy to drift from hardware docs.
- Study notes: good reference for pre-generic-table-style pinctrl drivers where SoC support is mostly declarative but low-level access is direct MMIO.

## `sources/bpf-next/drivers/pinctrl/pinctrl-zynq.c`
- Purpose: Xilinx Zynq pinctrl/pinmux/pinconf driver over a syscon-backed MIO register block, with static groups/functions and limited custom IO-standard pinconf support.
- Important symbols: `struct zynq_pinctrl`, `struct zynq_pctrl_group`, `struct zynq_pinmux_function`; `zynq_pinmux_set_mux()` writes mux fields per MIO or special SDIO WP/CD registers; `zynq_pinconf_cfg_get/set()` manage pull-up, tristate, slew, IO type, low-power receiver disable.
- Configuration/data model: `zynq_pins[]` exposes MIO0-53 plus four EMIO pseudo-pins for SD card WP/CD; many static group arrays define legal placements for peripherals. `zynq_pmux_functions[]` binds function names to mux values and, for SDIO WP/CD, dedicated selector registers.
- Dependencies: syscon/regmap, generic pinconf DT mapping, local `pinctrl-utils` free helper.
- Integration role: converts DT pinctrl states into syscon writes; no gpiochip in this file, only mux/config management.
- Risks: only pins `< ZYNQ_NUM_MIOS` support config ops, so EMIO pseudo-pins are mux-only. `PIN_CONFIG_POWER_SOURCE` is treated as IO-standard aliasing, which is a driver-specific interpretation. Static tables are dense and correctness-sensitive.
- Study notes: notable split between normal per-pin mux field programming and SDIO card-detect/write-protect selectors, which are handled as “functions” but not via normal pin mux registers.

## `sources/bpf-next/drivers/pinctrl/pinctrl-zynqmp.c`
- Purpose: firmware-driven Xilinx ZynqMP/Versal pinctrl driver that queries platform management firmware for pins, groups, functions, and pin configuration capabilities at runtime instead of hardcoding tables.
- Important symbols: `struct zynqmp_pinctrl`, `struct zynqmp_pctrl_group`, `struct zynqmp_pmux_function`; `zynqmp_pinctrl_prepare_pin_desc()` and `versal_pinctrl_prepare_pin_desc()` build pin descriptors; `zynqmp_pinctrl_prepare_function_info()` queries function/group topology; mux/config ops delegate to `zynqmp_pm_pinctrl_*` firmware calls.
- Configuration/data model: groups are discovered by querying per-pin group membership and per-function group IDs, then synthesized into names like `"eth0_0_grp"`. Extra single-pin groups are exposed by making `get_groups_count()` return `ngroups + npins`.
- Dependencies: Xilinx firmware interface (`xlnx-zynqmp.h`), query API `zynqmp_pm_query_data()`, family detection for ZynqMP vs Versal naming/numbering differences, generic pinconf DT map helpers.
- Integration role: thin Linux-side reflection layer over firmware-owned pinmux/pinconf state; Linux names and groups are derived from firmware metadata rather than register definitions.
- Risks: several limits are compile-time fixed (`MAX_GROUP_PIN`, `MAX_PIN_GROUPS`, response widths); firmware returning more data than expected would truncate behavior. `zynqmp_pinconf_cfg_set()` logs errors but returns `0` after the loop even if some config operations failed, which can hide partial failures. Group naming assumes stable firmware ordering.
- Study notes: important pattern is two-pass topology construction: first build groups from per-pin queries, then map those groups into per-function name lists and append single-pin groups for generic pinconf DT usage.

## `sources/bpf-next/drivers/pinctrl/pinmux.c`
- Purpose: core pinmux subsystem implementation: validates driver ops, converts pinctrl maps to executable settings, arbitrates pin ownership between mux users and GPIO, enables/disables mux settings, and provides debugfs plus generic function helpers.
- Important symbols: `pin_request()` / `pin_free()` enforce ownership and module refcounting; `pinmux_map_to_setting()` resolves function/group names to selectors; `pinmux_enable_setting()` requests all group pins, records `desc->mux_setting`, then calls driver `set_mux`; generic helper layer includes `pinmux_generic_add_pinfunction()` and radix-tree-backed lookup.
- Dependencies: internal `struct pin_desc` state from `core.h`, pinctrl and pinmux ops provided by individual drivers, debugfs under `CONFIG_DEBUG_FS`, radix tree for generic functions.
- Integration role: common execution engine beneath many drivers in this manifest. Drivers like `pinctrl-upboard.c` rely on generic function/group helpers defined here.
- Risks: ownership semantics depend on `ops->strict` and optional `function_is_gpio`; drivers that mis-declare these can allow double-use or false conflicts. `pinmux_select_write()` debugfs path directly invokes `set_mux()` without the full request/accounting flow, so it is operationally powerful and mainly for debugging. Core still uses devres for generic function descriptors, called out in comments as technical debt.
- Study notes: distinguish “mux owner” vs “gpio owner” in `struct pin_desc`; that split is central to how pinctrl and gpiolib coexist.

## `sources/bpf-next/drivers/pinctrl/pinmux.h`
- Purpose: internal header for pinmux core APIs and optional generic helper APIs.
- Important symbols: declarations for runtime pin request/free/direction helpers, map/setting conversion, debugfs dump helpers, and generic function registration/lookups under `CONFIG_GENERIC_PINMUX_FUNCTIONS`; `struct function_desc` wraps a `pinfunction` with driver-private data.
- Configuration role: extensive `#ifdef CONFIG_PINMUX` and `CONFIG_DEBUG_FS` stubs let callers compile cleanly when pinmux support is disabled.
- Dependencies: shared with core pinctrl code and individual drivers using generic function helpers.
- Risks: consumers compiled without `CONFIG_GENERIC_PINMUX_FUNCTIONS` only get `pinmux_generic_free_functions()` stub here; other generic helpers are unavailable, so driver Kconfig must select that option when needed.
- Study notes: this header documents the separation between subsystem-core APIs and optional generic registration convenience.

## `sources/bpf-next/drivers/pinctrl/pxa/Kconfig`
- Purpose: Kconfig entries for Marvell PXA pinctrl support.
- Important symbols/configuration: hidden `PINCTRL_PXA` selects `PINMUX`, `PINCONF`, `GENERIC_PINCONF`; user-visible `PINCTRL_PXA25X` and `PINCTRL_PXA27X` tristates default to `y` on matching architectures.
- Dependencies: gated by `ARCH_PXA || COMPILE_TEST`.
- Integration role: ensures the common PXA2xx core is only built when a concrete SoC family driver is enabled.
- Risks: no standalone prompt/enable for the common core; intended, but means family symbols fully control build inclusion.
- Study notes: straightforward family fan-out Kconfig, unlike QCOM’s large per-SoC matrix.

## `sources/bpf-next/drivers/pinctrl/pxa/Makefile`
- Purpose: build wiring for PXA pinctrl objects.
- Important symbols/configuration: both family configs pull in the shared `pinctrl-pxa2xx.o` plus a family-specific table file.
- Integration role: confirms `pinctrl-pxa2xx.c` is the reusable implementation layer while `pinctrl-pxa25x.c` and `pinctrl-pxa27x.c` are mainly data/probe shims.
- Risks: none visible; object composition is simple.
- Study notes: useful cue for where behavior lives versus where per-SoC data lives.

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa25x.c`
- Purpose: PXA25x-specific pin database plus probe glue for the shared PXA2xx engine.
- Important symbols: `pxa25x_pins[]` encodes each GPIO pin’s alternate functions using `PXA_GPIO_PIN`, `PXA_GPIO_ONLY_PIN`, `PXA_FUNCTION`; `pxa25x_pinctrl_probe()` maps AF, direction, and sleep-state register windows then calls `pxa2xx_pinctrl_init()`.
- Dependencies: local `pinctrl-pxa2xx.h`, OF match `"marvell,pxa25x-pinctrl"`, shared PXA2xx core.
- Integration role: purely declarative SoC layer defining mux names and mux values expected by the generic PXA2xx implementation.
- Risks: register-base pointer arithmetic uses `sizeof(base_af[0])` / `sizeof(base_dir[0])`, i.e. pointer size, not register stride in bytes; if literal in this source, that is suspicious and likely wrong for MMIO block stepping. Function names are duplicated across pins and become global function identifiers in the shared core.
- Study notes: the function list includes implicit `"gpio_in"`/`"gpio_out"` on most pins, which the common layer later promotes into actual pinctrl functions.

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa27x.c`
- Purpose: PXA27x-specific pin/function table and probe shim on top of the shared PXA2xx engine.
- Important symbols: large `pxa27x_pins[]` alternate-function database; `pxa27x_pinctrl_probe()` mirrors the PXA25x probe flow and delegates to `pxa2xx_pinctrl_init()`.
- Dependencies: same shared PXA2xx header/core, OF match `"marvell,pxa27x-pinctrl"`.
- Integration role: family-specific declarative layer for a larger/more complex mux space than PXA25x.
- Risks: same pointer-stride concern in base register derivation. The function table contains repeated names with different mux encodings per pin; correctness relies on the shared core looking up by both pin/group name and function name when programming hardware.
- Study notes: more multiplexed than PXA25x, including keypad, CIF, USB, AC97/I2S, SSP, LCD, and memory-card signals; a good stress case for the common builder logic.

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa2xx.c`
- Purpose: shared PXA2xx pinctrl/pinmux/pinconf implementation that turns per-pin declarative descriptions into one-pin groups and global function lists, and programs GAFR/GPDR/PGSR registers.
- Important symbols: `pxa2xx_build_functions()` deduplicates function names across all pins; `pxa2xx_build_groups()` derives per-function group name arrays; `pxa2xx_pmx_set_mux()` finds the pin/function descriptor and writes AF bits plus direction bit; `pxa2xx_pconf_group_get/set()` expose low-power sleep state via PGSR.
- Dependencies: generic pinconf DT mapping/free helpers, local PXA header macros and structs, MMIO register arrays passed from family drivers.
- Integration role: behavioral core for both PXA25x and PXA27x. Treats each pin as its own pinctrl group, so mux selection is effectively “choose function for this pin”.
- Risks: array sizing in `pxa2xx_pinctrl_init()` uses `roundup(maxpin, 16)` and `roundup(maxpin, 32)` as element counts, which seems much larger than needed and conceptually mixes max pin number with register-bank count. Function deduplication is by name only, so same logical function spanning multiple pins becomes one global function with multiple one-pin groups, which is intended but easy to misread.
- Study notes: `df->muxval` packs direction in bit 0 and alternate-function value in upper bits; `pxa2xx_pmx_set_mux()` splits that into GPDR and GAFR writes.

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa2xx.h`
- Purpose: shared PXA2xx data structures and macros for declarative pin/function tables.
- Important symbols: `PXA_FUNCTION`, `PXA_PIN`, `PXA_GPIO_PIN`, `PXA_GPIO_ONLY_PIN`, `PXA_PINCTRL_PIN`; structs `pxa_desc_function`, `pxa_desc_pin`, `pxa_pinctrl`; exported init entrypoint `pxa2xx_pinctrl_init()`.
- Configuration/data model: alternate-function entries carry a string name and packed `muxval`; GPIO-capable pins implicitly prepend `"gpio_in"` and `"gpio_out"` pseudo-functions.
- Dependencies: expects Linux pinctrl core types like `struct pingroup` and `struct pinfunction`.
- Integration role: defines the ABI between family table files and the common engine.
- Risks: the init prototype names the sleep register array parameter `base_gpsr[]`, while the implementation uses `base_pgsr[]`; harmless at C level but signals naming drift. Macros build compound literals for function arrays, so storage lifetime depends on static initialization contexts.
- Study notes: the header makes clear that PXA support is pin-centric, not multi-pin-group-centric.

## `sources/bpf-next/drivers/pinctrl/qcom/Kconfig`
- Purpose: Kconfig matrix for Qualcomm pinctrl drivers, including the shared TLMM core, PMIC pinctrls, and LPASS LPI variants.
- Important symbols/configuration: `PINCTRL_MSM` selects core pinctrl/pinmux/pinconf, gpiolib IRQ-chip support, hierarchy IRQ support, and `GENERIC_PINMUX_FUNCTIONS`; many SoC-specific configs are sourced from `Kconfig.msm`. Separate configs exist for SPMI PMIC, SSBI PMIC, and LPASS LPI families.
- Dependencies: top-level guard `ARCH_QCOM || COMPILE_TEST`; many entries also depend on `ARM64`, `OF`, `SPMI`, `GPIOLIB`, or `PINCTRL_LPASS_LPI`.
- Integration role: central feature matrix controlling an unusually wide family of Qualcomm pinctrl implementations.
- Risks: large option surface increases combinatorial build/test complexity. `PINCTRL_MSM` depends on `OF`, so non-DT Qualcomm builds cannot use that core path.
- Study notes: unlike PXA, this tree distinguishes main SoC TLMM, audio-subsystem LPI pinctrl, and PMIC-side controllers as separate driver families.

## `sources/bpf-next/drivers/pinctrl/qcom/Makefile`
- Purpose: build map for Qualcomm pinctrl drivers.
- Important symbols/configuration: `pinctrl-msm.o` is the common core behind many SoC objects; each SoC family has its own translation unit; PMIC and LPASS LPI cores are also shared objects with many thin per-platform frontends. `tlmm-test.o` is gated by `CONFIG_PINCTRL_TLMM_TEST`.
- Integration role: reveals architecture of the qcom subtree: common infrastructure plus many data-centric SoC drivers.
- Risks: broad object list suggests frequent churn and high maintenance load; build correctness strongly depends on Kconfig gating.
- Study notes: useful for locating where generic behavior likely lives (`pinctrl-msm.o`, `pinctrl-lpass-lpi.o`) versus per-SoC tables.
