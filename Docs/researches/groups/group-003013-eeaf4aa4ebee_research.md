## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-39x.c`
- Purpose: SoC-specific MVEBU pinctrl description for Armada 39x, exposing MPP 0..59 mux options and GPIO ranges through the shared `pinctrl-mvebu` core.
- Important symbols: variant bitmask enum (`V_88F6920`, `V_88F6925`, `V_88F6928`), `armada_39x_mpp_modes[]` declarative mux table, `armada_39x_mpp_controls[]` with one MMIO-backed control block, and two `MPP_GPIO_RANGE()` entries covering GPIOs 0..59.
- Dependencies/config: DT matches `marvell,mv88f6920-pinctrl`, `marvell,mv88f6925-pinctrl`, `marvell,mv88f6928-pinctrl`; uses `device_get_match_data()` to set `soc->variant`; final probe path is `mvebu_pinctrl_simple_mmio_probe()`.
- Integration role: thin adapter layer; all real pinctrl/pinmux behavior is delegated to `pinctrl-mvebu.c`, while this file supplies the pin/function catalog and variant gating via `MPP_VAR_FUNCTION()`.
- Risks: `armada_39x_pinctrl_info` is a single static mutable struct populated in probe, so multiple instances would share state; correctness depends on `nmodes = armada_39x_mpp_controls[0].npins` staying aligned with the declarative table length.
- Study notes: variant masks are attached per setting, not per pin; this is a good reference for how older MVEBU drivers model one-pin unnamed groups plus per-SoC function availability.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-ap806.c`
- Purpose: AP806 pinctrl definition for 20 MPP pins with a much smaller mux matrix than older Armada parts.
- Important symbols: `armada_ap806_mpp_modes[]`, single regmap-backed control block `MPP_FUNC_CTRL(0, 19, NULL, mvebu_regmap_mpp_ctrl)`, one GPIO range `0..19`, and `armada_ap806_pinctrl_probe()`.
- Dependencies/config: DT compatible is `marvell,ap806-pinctrl`; probe requires `pdev->dev.parent` because register access goes through the parent syscon/regmap; final registration uses `mvebu_pinctrl_simple_regmap_probe(pdev, pdev->dev.parent, 0)`.
- Integration role: pure descriptor layer for the MVEBU core, using regmap instead of direct MMIO.
- Risks: the function name `"i2c0", "sdk"` for MPP 5 looks inconsistent with the usual `"sck"` spelling used elsewhere; `armada_ap806_pinctrl_info` is a static mutable singleton set up in probe.
- Study notes: this file is the simplest regmap-backed example in the MVEBU family and useful for comparing against MMIO-backed variants.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-cp110.c`
- Purpose: pinctrl definition for CP110-family blocks, with SoC-integration-dependent availability of MPPs across Armada 7K, Armada 8K CPS/CPM, and standalone CP115.
- Important symbols: variant enum (`V_ARMADA_7K`, `V_ARMADA_8K_CPM`, `V_ARMADA_8K_CPS`, `V_CP115_STANDALONE`), very large `armada_cp110_mpp_modes[]` table for MPP 0..62, `mvebu_pinctrl_assign_variant()`, and single regmap control `MPP_FUNC_CTRL(0, 62, NULL, mvebu_regmap_mpp_ctrl)`.
- Dependencies/config: DT matches `marvell,armada-7k-pinctrl`, `marvell,armada-8k-cpm-pinctrl`, `marvell,armada-8k-cps-pinctrl`, `marvell,cp115-standalone-pinctrl`; requires a parent device/regmap and allocates `struct mvebu_pinctrl_soc_info` dynamically.
- Integration role: unlike simpler MVEBU descriptors, probe rewrites each mode’s `setting->variant` field based on pin index ranges before handing the table to the common regmap probe path.
- Risks: `mvebu_pinctrl_assign_variant()` mutates the shared static `armada_cp110_mpp_modes[]` array on every probe, so multi-instance reuse depends on these writes being identical and non-racing; availability is encoded by hardcoded `case 0 ... 31`, `32 ... 38`, etc., so table drift would silently break variant filtering.
- Study notes: this file demonstrates a different variant strategy from Armada 39x: availability is assigned in probe by pin range, not baked into each table entry up front.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-xp.c`
- Purpose: pinctrl support for Armada XP variants and a smaller 98DX32xx/42xx switch family subset, including suspend/resume save-restore of MPP registers.
- Important symbols: `enum armada_xp_variant`, `armada_xp_mpp_modes[]` for MV7823x/60/460, separate `mv98dx3236_mpp_modes[]`, per-variant `mpp_controls`/GPIO-range arrays, global `mpp_saved_regs`, and suspend/resume callbacks.
- Dependencies/config: DT matches `marvell,mv78230-pinctrl`, `marvell,mv78260-pinctrl`, `marvell,mv78460-pinctrl`, `marvell,98dx3236-pinctrl`, `marvell,98dx4251-pinctrl`; final probe is MMIO-backed via `mvebu_pinctrl_simple_mmio_probe()`.
- Integration role: selects one of several SoC descriptions at probe time, computes number of MPP registers from `nmodes`, allocates a suspend buffer, and relies on the MVEBU core for registration and DT mapping.
- Risks: `mpp_saved_regs` and `armada_xp_pinctrl_info` are global mutable state, so multiple devices would share suspend storage and selected variant; the switch handles `V_98DX3336` but no OF match entry exposes it here; suspend/resume assumes `control_data[0].base` is the correct contiguous register bank.
- Study notes: useful example of truncating a larger mode table by setting `soc->nmodes` from `npins` rather than `ARRAY_SIZE()`, and of adding platform-driver PM hooks around the common core.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-dove.c`
- Purpose: Dove-specific pinctrl driver for a non-uniform mux architecture where some functions are in normal MPP registers, some in PMU signal-select registers, some in an MPP4 bitfield, and some in global-config/syscon registers.
- Important symbols/config: register-offset macros (`MPP4_REGS_OFFS`, `PMU_REGS_OFFS`, `GC_REGS_OFFS`), custom control ops such as `dove_pmu_mpp_ctrl_*`, `dove_mpp4_ctrl_*`, `dove_audio1_ctrl_*`, `dove_twsi_ctrl_*`, control table `dove_mpp_controls[]`, and mixed-function `dove_mpp_modes[]`.
- Dependencies: requires clock access (`devm_clk_get()`), direct MMIO resources, optional explicit DT resources for MPP4/PMU/global-config, and fallback to `syscon_regmap_lookup_by_compatible("marvell,dove-global-config")` or hardcoded internal offsets.
- Integration role: richest MVEBU front-end here; it prepares per-control base pointers itself, wires nonstandard get/set/gpio hooks into the generic MVEBU core, then calls `mvebu_pinctrl_probe()` directly instead of the simple MMIO helper.
- Risks: heavy reliance on static globals (`mpp4_base`, `pmu_base`, `gconfmap`, `clk`) makes this effectively single-instance; fallback to hardcoded offsets is firmware-compatible but fragile; `clk_prepare_enable()` is not balanced on successful remove because this is a builtin driver with no remove path shown.
- Study notes: this is the best file for understanding how `struct mvebu_mpp_ctrl` can represent non-pin muxables and custom GPIO-eligibility logic, especially `dove_audio1_ctrl_gpio_req()` and `dove_audio1_ctrl_gpio_dir()`.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-kirkwood.c`
- Purpose: declarative Kirkwood/88F6xxx-family MVEBU pinctrl data covering several closely related SoCs and switch derivatives.
- Important symbols: variant macro `V(...)`, `enum kirkwood_variant`, large shared `mv88f6xxx_mpp_modes[]` table, per-SoC `mvebu_pinctrl_soc_info` instances (`mv88f6180_info`, `mv88f6190_info`, etc.), and OF match table carrying direct `soc_info` pointers.
- Dependencies/config: DT compatibles map directly to prebuilt `soc_info` objects; all variants use the generic MMIO probe helper `mvebu_pinctrl_simple_mmio_probe()`.
- Integration role: simplest MVEBU style besides Orion: per-compatible data object is already fully populated, probe only assigns `platform_data`.
- Risks: `nmodes` is set to `ARRAY_SIZE(mv88f6xxx_mpp_modes)` even for SoCs whose control range is shorter, so correctness relies on the core ignoring mode entries whose `pid` has no group; the shared mode table contains many variant-gated duplicates, which is easy to regress when adding pins or variants.
- Study notes: useful reference for the “single shared mode table + variant mask filtering + per-compatible soc_info” pattern.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-mvebu.c`
- Purpose: common MVEBU pinctrl core implementing pinctrl, pinmux, pinconf, DT translation, GPIO-range hookup, and generic MMIO/regmap control backends.
- Important symbols: internal objects `mvebu_pinctrl`, `mvebu_pinctrl_group`, `mvebu_pinctrl_function`; backend helpers `mvebu_mmio_mpp_ctrl_get/set()` and `mvebu_regmap_mpp_ctrl_get/set()`; registration entry points `mvebu_pinctrl_probe()`, `mvebu_pinctrl_simple_mmio_probe()`, `mvebu_pinctrl_simple_regmap_probe()`.
- Dependencies/config: uses Linux pinctrl/pinmux/pinconf frameworks, DT properties `marvell,function` and `marvell,pins`, gpio range registration through `pinctrl_add_gpio_range()`, and either raw MMIO or syscon/regmap access supplied by SoC front-ends.
- Integration role: all MVEBU front-end files reduce to building `struct mvebu_pinctrl_soc_info`; this file turns that declarative data into groups, functions, settings, and runtime ops.
- Risks: `mvebu_pinctrl_dt_node_to_map()` increments `n` only for valid pins/groups but stores `*num_maps = nmaps`, so invalid entries can leave unused map slots counted as valid; `mvebu_pinmux_set()` error logging uses `func->groups[gid]` even though `gid` is a global group index, not necessarily an index into that function’s group array; several helpers mutate settings flags in-place, so front-end mode tables are not immutable after probe.
- Study notes: the key mental model is “controls define muxable units; modes attach settings to pins/groups; functions are synthesized by scanning settings.” The unnamed-control path is especially important: one control range becomes per-pin groups named `mpp%d`.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-mvebu.h`
- Purpose: shared ABI/header for MVEBU front-end drivers and the common core.
- Important symbols: `struct mvebu_mpp_ctrl_data`, `struct mvebu_mpp_ctrl`, `struct mvebu_mpp_ctrl_setting`, `struct mvebu_mpp_mode`, `struct mvebu_pinctrl_soc_info`; builder macros `MPP_FUNC_CTRL`, `MPP_FUNC_GPIO_CTRL`, `MPP_VAR_FUNCTION`, `MPP_FUNCTION`, `MPP_MODE`, `MPP_GPIO_RANGE`.
- Dependencies/config: depends on `struct regmap`, `struct pinctrl_gpio_range`, and Linux types/bools; function prototypes expose both raw backends and simplified probe helpers.
- Integration role: this header is the contract between SoC descriptor files and `pinctrl-mvebu.c`; almost all per-SoC code is assembled with the macros here.
- Risks: `variant` fields are only `u8`, so front-end variant schemes must stay within 8 bits; macro-generated `pins` arrays are embedded compound literals, so users rely on static storage lifetime from file-scope initializers.
- Study notes: `MPP_VAR_FUNCTION()` hides subnames when `CONFIG_DEBUG_FS` is off, so subname strings are debug-only metadata rather than functional identifiers.

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-orion.c`
- Purpose: Orion-family pinctrl front-end for SoCs whose last four MPP pins live in a separate high-offset register instead of the contiguous main MPP block.
- Important symbols: globals `mpp_base` and `high_mpp_base`, custom control ops `orion_mpp_ctrl_get/set()`, variant enum (`V_5181`, `V_5182`, `V_5281`), `orion_mpp_modes[]`, one unnamed control over pins 0..19, and per-SoC `mvebu_pinctrl_soc_info` objects.
- Dependencies/config: probe maps two MMIO resources rather than using the common simple-MMIO helper; OF compatibles select prebuilt `soc_info` objects.
- Integration role: custom accessor hides the split-register layout so the generic MVEBU core can still treat the block as a linear MPP space.
- Risks: `mpp_base` and `high_mpp_base` are global singletons; `orion_mpp_ctrl_get/set()` ignore their `data` parameter and rely entirely on globals; correctness of GPIO availability is variant-dependent and encoded separately from the shared mode table.
- Study notes: good example of adapting awkward register topology with a tiny custom get/set shim instead of changing the shared core.

## `sources/bpf-next/drivers/pinctrl/nomadik/Kconfig`
- Purpose: Kconfig menu fragment for Nomadik/U8500-family pinctrl drivers and the ABx500 mixed-signal GPIO/pinctrl support.
- Important symbols/config: `PINCTRL_ABX500`, `PINCTRL_AB8500`, `PINCTRL_AB8505`, `PINCTRL_NOMADIK`, `PINCTRL_STN8815`, `PINCTRL_DB8500`; dependency structure splits ABx500 support from Nomadik SoC pinctrl support.
- Dependencies: ABx500 requires `AB8500_CORE`; Nomadik requires `OF`, selects `PINMUX`, `PINCONF`, `GPIOLIB`, and `GPIO_NOMADIK`.
- Integration role: gates which objects in the local `Makefile` are built and which init helpers in `pinctrl-abx500.h` are real versus stubbed.
- Risks: none in logic, but `PINCTRL_AB8500`/`PINCTRL_AB8505` depend on both `PINCTRL_ABX500` and architecture/test options, so missing parent config will silently omit the subdrivers.
- Study notes: this directory contains two independent stacks: ABx500 PMIC GPIO/pinctrl and Nomadik SoC pinctrl.

## `sources/bpf-next/drivers/pinctrl/nomadik/Makefile`
- Purpose: object list wiring Kconfig symbols to built translation units for the Nomadik directory.
- Important symbols/config: `obj-$(CONFIG_PINCTRL_ABX500) += pinctrl-abx500.o`, plus separate objects for `pinctrl-ab8500.o`, `pinctrl-ab8505.o`, `pinctrl-nomadik.o`, `pinctrl-nomadik-stn8815.o`, `pinctrl-nomadik-db8500.o`.
- Dependencies/integration: `pinctrl-ab8500.o` and `pinctrl-ab8505.o` provide SoC data/init helpers consumed by `pinctrl-abx500.o`; the rest are separate Nomadik-family drivers not shown here.
- Risks: build composition is split, so enabling `PINCTRL_AB8500` or `PINCTRL_AB8505` without `PINCTRL_ABX500` is prevented only by Kconfig, not Makefile logic.
- Study notes: useful to confirm the ABx500 implementation is layered as one common driver plus per-chip data files.

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-ab8500.c`
- Purpose: AB8500-specific data tables for the common ABx500 pinctrl/GPIO driver: pin descriptions, groups, functions, alternate-function encoding, GPIO ranges, and IRQ-capable GPIO clusters.
- Important symbols: pin constants `AB8500_PIN_*`, `ab8500_pins[]`, `ab8500_pinranges[]`, large group/function tables, `ab8500_alternate_functions[]`, `ab8500_gpio_irq_cluster[]`, and exported initializer `abx500_pinctrl_ab8500_init()`.
- Dependencies/config: includes AB8500 interrupt definitions from `<linux/mfd/abx500/ab8500.h>` and ABx500 framework macros/types from `pinctrl-abx500.h`.
- Integration role: pure data provider; `pinctrl-abx500.c` calls `abx500_pinctrl_ab8500_init()` to obtain the `ab8500_soc` descriptor at probe time.
- Risks: correctness is entirely table-driven, so duplicated/mistyped group names or wrong `ALTERNATE_FUNCTIONS()` bit metadata will misconfigure hardware without much runtime validation; GPIO numbering has explicit holes, so range edits must preserve the sparse numbering model.
- Study notes: group names encode both function family and mux column, e.g. `_d_1`, `_a_1`; the alternate-function comments are important for understanding why “default” may mean either `GPIOSEL=0` or `GPIOSEL=1`.

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-ab8505.c`
- Purpose: AB8505-specific companion data for the ABx500 core, analogous to `pinctrl-ab8500.c` but for a much smaller exposed pin set.
- Important symbols: `ab8505_pins[]`, `ab8505_pinranges[]`, group/function arrays, `ab8505_alternate_functions[]`, IRQ cluster table, and `abx500_pinctrl_ab8505_init()`.
- Dependencies/config: same layering as AB8500, using AB8500/AB9540 interrupt IDs and ABx500 helper macros.
- Integration role: supplies one `abx500_pinctrl_soc_data` instance used by the common ABx500 probe path.
- Risks: `ab8505_functions[]` contains `FUNCTION(extvibra)` twice, which is likely an accidental duplicate function entry; as with AB8500, the alternate-function encoding is table-heavy and sparse GPIO numbering makes edits error-prone.
- Study notes: compare this file with AB8500 to see how the same common core scales down to a mostly sparse GPIO namespace with fewer mux options.

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-abx500.c`
- Purpose: common ABx500 GPIO+pinctrl driver implementing GPIO operations, pinmux, pinconf, DT parsing, IRQ mapping, and per-pin alternate-function programming for AB8500/AB8505-style PMIC GPIO blocks.
- Important symbols/config: GPIO register offsets (`AB8500_GPIO_SEL*`, `DIR*`, `OUT*`, `PUD*`, `IN*`, `ALTFUN`), runtime struct `abx500_pinctrl`, GPIO helpers `abx500_gpio_get_bit()` / `abx500_gpio_set_bits()`, mux helpers `abx500_set_mode()` / `abx500_pmx_set()`, DT helpers `abx500_dt_*`, and platform driver `abx500_gpio_driver`.
- Dependencies: ABx500 MFD register accessors, Linux GPIO/pinctrl/pinconf helpers, OF matching on `stericsson,ab8500-gpio` and `stericsson,ab8505-gpio`, and per-SoC descriptors from `pinctrl-ab8500.c` / `pinctrl-ab8505.c`.
- Integration role: this is the executable implementation; per-SoC files only provide tables. Probe chooses a SoC descriptor, registers a gpiochip, then registers pinctrl and maps GPIO-to-pin ranges.
- Risks: GPIO callbacks mix 0-based gpiochip offsets with 1-based hardware numbering in inconsistent ways (`abx500_gpio_get()` subtracts 1, while `set`/`direction_*` do not), which is a visible off-by-one hazard; `ABX500_ALT_C` programming writes `af.alt_bit2` twice instead of splitting across bit1/bit2, which looks suspicious; `abx500_find_pin_name()` may return `NULL`, yet config-map creation does not reject it before storing into `group_or_pin`.
- Study notes: the driver is an example of a pinctrl implementation where “GPIO mode” is not uniform across pins and must be looked up from per-range metadata (`abx500_pinrange.altfunc`).

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-abx500.h`
- Purpose: shared descriptor/header for the ABx500 pinctrl stack.
- Important symbols: enums for mux modes and pull settings, `struct abx500_function`, `struct abx500_pingroup`, `struct alternate_functions`, `struct abx500_gpio_irq_cluster`, `struct abx500_pinrange`, `struct abx500_pinctrl_soc_data`, plus helper macros like `ALTERNATE_FUNCTIONS`, `GPIO_IRQ_CLUSTER`, and `ABX500_PINRANGE`.
- Dependencies/config: conditional declarations/stubs for `abx500_pinctrl_ab8500_init()` and `abx500_pinctrl_ab8505_init()` depend on `CONFIG_PINCTRL_AB8500` / `CONFIG_PINCTRL_AB8505`.
- Integration role: this is the contract between the common implementation in `pinctrl-abx500.c` and chip-specific data files.
- Risks: pin numbers and GPIO offsets are intentionally not the same as gpiochip callback offsets, so consumers must be careful with the 1-based numbering convention embedded in these descriptors.
- Study notes: `alternate_functions` is the core abstraction for this stack; unlike MVEBU’s direct mux values, ABx500 needs per-pin bit-position metadata plus per-mode encoded values.
