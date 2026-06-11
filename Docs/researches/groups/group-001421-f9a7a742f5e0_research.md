## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_translate_dce110.c`
Purpose: ASIC-specific `hw_translate` backend for DCE11 that maps MMIO GPIO register offsets/masks to logical `gpio_id`/enum pairs and back. Important symbols are `offset_to_id`, `id_to_offset`, and static `funcs`; `id_to_offset` also derives `offset_y`, `offset_en`, and `offset_mask` by fixed `+2/+1/-1` arithmetic, so it depends on the legacy register block layout defined in `dce_11_0_*` headers. Integration is through `dal_hw_translate_dce110_init()` assigning `tr->funcs`; risks/study points are the asymmetric DDC handling (offset lookup sets only `en`, not `id`), explicit non-support for power-sequencer/debug registers, and many `ASSERT_CRITICAL(false)` paths that turn bad tables into runtime failures.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce110/hw_translate_dce110.h`
Declaration-only shim for the DCE11 translator init entry point. It forward-declares `struct hw_translate` and lets version dispatch wire this implementation into the generic GPIO service; all behavior lives in the `.c`, so this header adds no guards beyond basic type exposure.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.c`
Purpose: DCE12 factory backend that builds HPD/DDC register tables and populates `hw_factory_funcs` plus `number_of_pins`. Key configuration is the `REG`/`REGI` address macros over `soc15`/`vega10` base segments, `hpd_regs[]`, `ddc_*_regs[]`, and `define_*_registers()` which attach per-pin register metadata to `hw_hpd`/`hw_ddc`. Integration is via `dal_hw_factory_dce120_init()`; risks are no bounds checks on `en`, `init_generic`/`get_generic_pin` left `NULL` despite `GPIO_ID_GENERIC` count being 7, and duplicated `SF_HPD` macro definitions which are harmless but noisy.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_factory_dce120.h`
Small public declaration for `dal_hw_factory_dce120_init()`. It exists so the generic factory dispatcher can select this backend without pulling in implementation details.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.c`
DCE12 translator equivalent of the DCE11 file, but register addresses are computed with `REG()` against `soc15`/`vega10` segment bases instead of legacy flat `mm*` constants. `offset_to_id` and `id_to_offset` keep the same logical coverage and the same derived-offset convention, so integration and risks are similar: DDC lookup is intentionally partial, unsupported registers return `false`, and correctness depends entirely on hardware headers matching the assumed contiguous GPIO register layout.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce120/hw_translate_dce120.h`
Declaration header for the DCE12 `hw_translate` init function. It is a thin ABI surface used by version-based setup code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_factory_dce60.c`
Purpose: DCE6 factory backend for pre-SOC15 hardware using flat `mm*` register defines. Important symbols are the DCE6-specific `HPD_REG_LIST_DCE6`/`HPD_MASK_SH_LIST_DCE6`, shared DDC register-table expansion from `ddc_regs.h`, and the `funcs` table with no generic support. Integration is straightforward through `dal_hw_factory_dce60_init()`; study notes are that HPD numbering is 1..6 here, generic callbacks remain `NULL`, and the file assumes callers never ask for features whose register tables were not installed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_factory_dce60.h`
Header exposing `dal_hw_factory_dce60_init()`. No extra contracts or feature guards are defined here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_translate_dce60.c`
Purpose: DCE6 translator with legacy support for `GPIO_ID_GPIO_PAD` in addition to DDC/HPD/generic/sync/GSL. `index_from_vector()` is the notable helper: it converts a single-bit mask to a pad index, and `offset_to_id()` uses it for `mmGPIOPAD_A`; `id_to_offset()` mirrors this with `info->mask = (1 << en)`. Risks/study points are the assumption that GPIOPAD masks are one-hot, the use of `BREAK_TO_DEBUGGER()` instead of `ASSERT_CRITICAL`, and the same fixed `offset±{1,2}` derivation used across all supported blocks.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce60/hw_translate_dce60.h`
Declaration for the DCE6 translator init function. It is used by version dispatch and carries no policy itself.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_factory_dce80.c`
DCE8 factory backend; structurally it is the DCE6 factory updated to `dce_8_0_*` headers. It defines HPD/DDC register tables, leaves generic support unset, and publishes pin counts and function pointers via `dal_hw_factory_dce80_init()`. Main risk is still unchecked `en` indexing and the implicit contract that no generic GPIO operations will be requested on this generation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_factory_dce80.h`
Minimal declaration header for DCE8 factory initialization. It exists only to support central dispatch.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_translate_dce80.c`
DCE8 translator, again matching the DCE6 logic including GPIOPAD support via `index_from_vector()`. Dependencies are `dce_8_0_*` and `smu_7_0_1_d.h`; integration is through the shared `hw_translate_funcs` table. Risks are identical to DCE6: one-hot mask assumptions, debug-break failure handling, and no protection if hardware layout diverges from the hardcoded offset arithmetic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dce80/hw_translate_dce80.h`
Public prototype for `dal_hw_translate_dce80_init()`. This is a thin declaration layer with no data definitions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.c`
Purpose: first-DCN factory backend, adding generic GPIO mux support on top of HPD/DDC. Important configuration is the `REG`/`REGI` base-address machinery, shared `hpd_regs.h` and `ddc_regs.h`, plus `generic_regs[]`, `generic_shift[]`, and `generic_mask[]` from `generic_regs.h`; `funcs` wires `dal_hw_generic_init/get_pin` and `define_generic_registers()`. Risk/study note: `number_of_pins[GPIO_ID_GENERIC] = 7` but only two `generic_regs` entries exist, so the logical generic-pin space is larger than the mux-register table and callers must not assume every generic enum has a dedicated mux block.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_factory_dcn10.h`
Declaration-only header for DCN1.0 factory setup. It provides the hook used by version dispatch.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.c`
DCN1.0 translator using SOC15-style computed register bases. It maps generic/HPD/sync/GSL/DDC blocks much like DCE12, and installs the pair of conversion functions through `dal_hw_translate_dcn10_init()`. Risks are the same asymmetries as earlier translators plus a visible mismatch with the factory: the translator accepts generic A..G while the factory only materializes two generic mux register sets.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn10/hw_translate_dcn10.h`
Thin declaration for DCN1.0 translation initialization. No extra metadata is exposed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.c`
Purpose: DCN2.0 factory backend with DCN2 DDC/AUX register model (`phy_aux_cntl`, `dc_gpio_aux_ctrl_5`) and generic mux support. Important symbols are the DCN base macros, `ddc_*_regs_dcn[]`, per-port `ddc_shift[]`/`ddc_mask[]`, and `define_*_registers()` assigning port-indexed shift/mask tables. Risks: `number_of_pins` says generic=4 and GSL=0, but generic tables still only have two entries and GSL translate support exists elsewhere; DDC arrays include VGA fallback but no explicit I2CPAD entry.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_factory_dcn20.h`
Declaration header for `dal_hw_factory_dcn20_init()`. It is part of the central ASIC selection surface.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.c`
Purpose: DCN2.0 translator for a reduced GPIO feature set. It still recognizes generic/HPD/GSL/DDC offsets in `offset_to_id`, but `id_to_offset` only supports DDC, generic, and HPD; `GPIO_ID_SYNC` is gone, `GPIO_DDC_LINE_I2C_PAD` is rejected, and every `GPIO_ID_GSL` case is marked “not implmented”. Study note: this makes translation asymmetric and leaves visible tension with factory pin counts, which set `GPIO_ID_GSL` to 0 while offset decoding still recognizes `DC_GPIO_GENLK_A`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn20/hw_translate_dcn20.h`
Declaration-only header for DCN2.0 translator initialization. Its role is purely to expose the init symbol.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.c`
DCN2.1 factory backend for Renoir-class hardware, using `DMU_BASE__INST0_SEG*` addressing and a smaller hardware footprint. Key data are `hpd_regs[]` with five entries, `ddc_*_regs_dcn[]` with five DDC ports, and a single `generic_regs[]` entry; `funcs` still advertises generic/DDC/HPD support. Risks are significant mismatches: `number_of_pins` says DDC data/clock = 8 and generic = 4, but the actual register arrays are much smaller, so correctness depends on higher layers never requesting unsupported enums.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_factory_dcn21.h`
Prototype header for DCN2.1 factory setup. The closing comment names DCN20, which is just a comment mismatch but worth noting when grepping.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.c`
Renoir translator reflecting the reduced port set: `offset_to_id()` supports HPD 1..6, GSL, DDC1..5, and VGA, but no DDC6, no I2CPAD, and no sync. `id_to_offset()` likewise uses `DC_GPIO_DDC5_*` masks as the template and rejects GSL emission entirely. Integration is standard through `funcs`; the main study point is that this file deliberately narrows the valid GPIO universe relative to older DCN code, so callers must align enums with the ASIC’s real port inventory.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn21/hw_translate_dcn21.h`
Declaration header for the DCN2.1 translator init function. It only forwards `struct hw_translate` and the init symbol.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_factory_dcn30.c`
Purpose: DCN3.0 factory with DCN2-style DDC/AUX programming and two generic mux blocks. Dependencies include multiple IP offset/sh-mask headers (`dcn`, `dpcs`, `mmhub`, `nbio`) because the register namespace is spread across IP blocks. Risks mirror DCN2.0: generic pin count is 4 but only two generic register sets exist, `GPIO_ID_GSL` count is 0 despite shared translator recognition, and DDC port shape is encoded through array layout rather than explicit validation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_factory_dcn30.h`
Declaration-only header for DCN3.0 factory initialization. It is used by the cross-generation dispatcher.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_translate_dcn30.c`
DCN3.0 translator for generic/HPD/GSL/DDC blocks, with no sync or I2CPAD emission. It maps DDC1..6 and VGA, generic A..G, and HPD1..6, but all GSL outputs are intentionally rejected in `id_to_offset()`. Study note: like DCN2.x, offset decoding is broader than the factory’s advertised supported logical counts, so safe usage depends on external filtering.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn30/hw_translate_dcn30.h`
Prototype header for the DCN3.0 translator init symbol. No data or macros are introduced here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.c`
Purpose: DCN3.1.5 factory with locally hardcoded `DCN_BASE__INST0_SEG*` constants instead of relying on external IP-base headers. Important symbols are the `reg`-prefixed `REG`/`REGI` macros, five-entry HPD table, five DDC ports plus VGA, and two generic mux blocks. Risks: pin counts still advertise generic=4 and DDC=8 while the concrete tables are smaller, so this backend encodes a sparse logical space and requires callers to avoid unsupported indices.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_factory_dcn315.h`
Header exposing `dal_hw_factory_dcn315_init()`. Its function is strictly to make the backend selectable from the common factory dispatcher.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.c`
DCN3.1.5 translator matching the reduced DDC topology: DDC1..5 plus VGA are supported, DDC6/I2CPAD are not, generic A..G are accepted, HPD1..6 are accepted, and GSL emission is still stubbed out. The manually defined segment constants are ABI-relevant because every translated register offset is computed from them; bad constants would break all GPIO addressing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn315/hw_translate_dcn315.h`
Declaration-only init header for DCN3.1.5 translation. It contains no generation-specific policy beyond exposing the symbol.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
Purpose: DCN3.2 factory for a five-HPD, five-DDC-port platform. Notable configuration is the dummy DDC slot inserted into `ddc_*_regs_dcn[]` for missing physical ports, followed by a VGA entry; this makes array indices line up with logical enum positions. Risks/study points are that the dummy slot is silently valid from the array’s perspective, generic counts still exceed concrete generic register tables, and correctness depends on callers understanding that some logical DDC indices map to zeroed register definitions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.h`
Minimal declaration for `dal_hw_factory_dcn32_init()`. It is part of the version-selection interface only.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
DCN3.2 translator reflecting the same reduced topology as the factory: generic A..F, HPD1..5, GSL recognition, and DDC1..5 plus VGA. `id_to_offset()` rejects GSL, sync, and I2CPAD, and its DDC masks are based on `DC_GPIO_DDC1_*` rather than a highest-numbered port template. Study note: this file matches the factory’s five-port DDC idea better than older DCN variants, but generic logical count still exceeds the number of concrete mux register descriptors.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.h`
Declaration header for DCN3.2 translator initialization. No implementation detail is exposed beyond the init prototype.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`
Purpose: DCN4.01 factory backend with four real DDC ports, two dummy DDC slots, VGA fallback, and nominal generic support. Important symbols are the trimmed `hpd_regs[]` table, DDC arrays with explicit dummy entries, and shared generic mux machinery. The biggest visible risk is inconsistency: `number_of_pins[GPIO_ID_HPD] = 5` but `hpd_regs[]` only has four entries because `hpd_regs(4)` is commented out, so `define_hpd_registers()` can index out of bounds if HPD5 is requested.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.h`
SPDX/MIT header exposing `dal_hw_factory_dcn401_init()`. It is a pure declaration file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`
DCN4.01 translator for a further-pruned topology: generic A..F, HPD1..5, GSL recognition, and only DDC1..4 plus VGA. `id_to_offset()` has the DDC5 cases commented out, rejects I2CPAD and all GSL emissions, and still uses the common offset arithmetic on success. Risk: this translator advertises HPD5 and multiple generic pins, while the paired factory has an undersized HPD register table and sparse generic register coverage.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.h`
Declaration-only header for the DCN4.01 translation init entry point. Its scope is limited to type/symbol exposure.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
Purpose: DCN4.2 factory for hardware where legacy `DC_GPIO_HPD_*` GPIO registers are gone. Key changes are the local override of `HPD_REG_LIST` to expose only `DC_HPD_INT_STATUS` and `DC_HPD_TOGGLE_FILT_CNTL`, and generic support reduced to zeroed placeholder tables (`SF_GENERIC` writes `0`, all `generic_*` structs are zero-initialized). Integration is still through standard factory callbacks, but risks are high: generic pin counts remain nonzero despite stubbed register tables, and HPD/generic semantics have diverged sharply from older backends.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.h`
MIT-licensed declaration header for `dal_hw_factory_dcn42_init()`. It is the public hook used by common factory dispatch.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
Purpose: DCN4.2 translator rewritten around new HPD register identities. `offset_to_id()` ignores `mask` and identifies HPD lines solely from `HPD*_DC_HPD_INT_STATUS` offsets; it only supports HPD and DDC1..5/VGA, while `id_to_offset()` supports DDC only and rejects HPD/generic/GSL entirely. Study note: translation is intentionally asymmetric here, matching the hardware’s HPD model but making `dal_gpio_get_pin_info()` unusable for HPD on this generation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.h`
Declaration header for DCN4.2 translation with one extra visible contract: if `DAL_EMULATION_SUPPORTED` is defined, an emulated init function is also expected. Otherwise it is the usual init-only surface.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/ddc_regs.h`
Shared macro layer for synthesizing DDC register/shift/mask tables across ASIC families. Important symbols are `DDC_REG_LIST*`, `DDC_MASK_SH_LIST*`, `struct ddc_registers`, and `struct ddc_sh_mask`; these encode both classic GPIO DDC registers and newer DCN2 AUX-control fields. Integration is via inclusion into factory files that predefine `REG`/`SF_DDC`; risks are macro brittleness and one visibly suspicious unused helper, `ddc_i2c_clk_regs_dcn2`, whose expansion does not match the two-argument `DDC_REG_LIST_DCN2` form.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/generic_regs.h`
Shared register-description macros and types for generic GPIO mux blocks. `GENERIC_REG_LIST`, `GENERIC_MASK_SH_LIST`, `struct generic_registers`, and `struct generic_sh_mask` define a mux register plus two bitfields (`GENERIC_EN`, `GENERIC_SEL`) on top of base GPIO regs. Integration depends on callers predefining `REG` and `SF_GENERIC`; study note is that this models mux-control blocks, not every logical generic GPIO bit, which explains some later sparse-table backends.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_base.c`
Purpose: top-level GPIO object API: open/close, get/set value, change mode, config, sync-source lookup, creation, and destruction. Important symbols are `dal_gpio_create()`, `dal_gpio_destroy()`, `dal_gpio_get_pin_info()`, and the `switch`es that dispatch into `gpio_service->factory`/`translate`; integration role is to bridge public `struct gpio` handles to ASIC-specific `hw_*` containers. Risks/study points: generic callbacks are called without NULL checks, so unsupported generic backends rely on higher layers never creating them; sync/GSL objects are not instantiated even though enums exist; and `dal_gpio_get_sync_source()` only maps a subset of HPD/generic enums.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_regs.h`
Base register-description type shared by HPD/DDC/generic backends. `struct gpio_registers` stores register address, mask, and shift triplets for `MASK`, `A`, `EN`, and `Y`, which all backend-specific register structs embed as their first member.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_service.c`
Purpose: service-level lifecycle, busyness tracking, GPIO/DDC/IRQ creation, and factory/translator orchestration. Important symbols are `dal_gpio_service_create()`, `dal_gpio_service_open()`, `dal_gpio_create_ddc()`, and the `busyness[GPIO_ID_COUNT]` arrays sized from `factory.number_of_pins`; integration role is central coordination between public GPIO objects and ASIC-specific register tables. Risks are unchecked function pointers for generic operations, sparse logical spaces that can still be indexed via `en`, and offset-based IRQ/DDC creation depending entirely on translator correctness.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_service.h`
Header defining `struct gpio_service` and the private open/close/lock helpers used across the GPIO subsystem. The struct embeds both `hw_translate` and `hw_factory`, making it the state object that ties version-specific backends to public GPIO operations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hpd_regs.h`
Shared HPD register-table macro layer. Important pieces are the `ONE_MORE_*` indirection that converts 0-based array IDs into 1-based legacy HPD GPIO bit names, `HPD_REG_LIST`, `HPD_MASK_SH_LIST`, and the `hpd_registers`/`hpd_sh_mask` structs. Integration is via factory files that provide `REGI`/`SF_HPD`; the main study point is that newer backends like DCN4.2 override these macros because the old `DC_GPIO_HPD_*` registers disappeared.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.c`
Purpose: hardware DDC pin implementation, especially pad-mode configuration between I2C and AUX. Key symbols are `set_config()`, the `hw_gpio_pin_funcs` table, and `dal_hw_ddc_init()`/`dal_hw_ddc_get_pin()`; `set_config()` touches pull-down bits, AUX/I2C mode bits, EDID detect polling, and newer DCN2 `AUX_PAD_RXSEL`/`DDC_PAD_I2CMODE` fields when those registers exist. Risks/study notes: behavior is heavily register-layout dependent, VGA and I2CPAD have special cases, and the code assumes the DDC data pin is authoritative for pad-mode programming.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_ddc.h`
Type and API definition for hardware DDC pins. `struct hw_ddc` extends `hw_gpio` with pointers to per-ASIC register/shift/mask tables, and the header exposes construction and pin-extraction helpers used by factories and GPIO creation code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.c`
Central version-to-backend dispatcher for GPIO factories. It selects one ASIC-specific `dal_hw_factory_*_init()` based on `enum dce_version`, with an SI-only compile-time guard around DCE6 support, and populates the caller’s `hw_factory`. Study note: this file is the authoritative list of supported GPIO factory backends visible in this subset, including new DCN4.01 and DCN4.2 generations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_factory.h`
Core factory abstraction. `struct hw_factory` carries `number_of_pins[GPIO_ID_COUNT]` plus a vtable of constructors, pin extractors, and register-definition hooks for DDC/HPD/generic objects; every backend in this subset fills this structure, and `gpio_service` relies on these callbacks without much defensive validation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_generic.c`
Purpose: hardware generic GPIO mux implementation. `set_config()` is the main logic, programming `GENERIC_EN` and `GENERIC_SEL` in the mux register described by `generic_regs.h`; `dal_hw_generic_init()` and `dal_hw_generic_get_pin()` provide object creation/extraction. Risk/study point: the constructor validates `en` against `GPIO_DDC_LINE_MAX`, which looks like copy/paste from DDC code rather than a generic-specific limit, so enum-range safety depends on external discipline.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/hw_generic.h`
Definition header for `struct hw_generic` and its helpers. It mirrors `hw_ddc.h`: a `hw_gpio` base plus per-ASIC register/shift/mask pointers, with a container macro used by the implementation and factories.
