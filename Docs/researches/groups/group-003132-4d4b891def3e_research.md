## `sources/bpf-next/drivers/regulator/rtq6752-regulator.c`
- Purpose: I2C regulator driver for Richtek RTQ6752 exposing two rails, `rtq6752-pavdd` and `rtq6752-navdd`, through the regulator core.
- Key symbols/config: `rtq6752_priv` tracks `regmap`, optional `enable_gpio`, mutex, and shared `enable_flag`; `rtq6752_set_vdd_enable()/disable()` gate chip power, switch regcache between live/cache-only modes, and only drop the external enable when both rails are off; descriptors use linear 5.0V + 50mV steps (`RTQ6752_VOUT_NUM=47`), shared enable register `RTQ6752_REG_CHSWITCH`, active-discharge bits in `RTQ6752_REG_OPTION1`.
- Dependencies/integration/risk notes: depends on `i2c`, `regmap`, `gpio_desc`, and regulator regmap helpers; probe assumes EN defaults high and initializes soft-start delay registers to minimum via `rtq6752_init_device_properties()`; notable risks are shared-power sequencing bugs if `enable_flag` desynchronizes, minimal fault reporting (`REGULATOR_ERROR_REGULATION_OUT` only), and implicit reliance on regcache state around external GPIO power cycling.

## `sources/bpf-next/drivers/regulator/s2dos05-regulator.c`
- Purpose: platform regulator driver for Samsung `s2dos05`, registering four LDOs and one buck from an MFD-provided PMIC regmap.
- Key symbols/config: macro-generated `BUCK_DESC`/`LDO_DESC` fill `struct regulator_desc`; a single `s2dos05_ops` handles linear voltage mapping, enable/disable, and active discharge; register/bit definitions come from `<linux/regulator/s2dos05.h>` and `<linux/mfd/samsung/core.h>`.
- Dependencies/integration/risk notes: integrates as a child `platform_driver`, reading `iodev->regmap_pmic` from parent `sec_pmic_dev`; `device_set_of_node_from_dev()` backfills DT context when child lacks its own node; risks are mostly descriptor/header coupling and macro opacity, since all rail-specific behavior is encoded in constants rather than explicit code paths.

## `sources/bpf-next/drivers/regulator/s2mpa01.c`
- Purpose: Samsung S2MPA01 PMIC regulator driver covering 26 LDOs and 10 bucks with per-buck ramp-delay handling.
- Key symbols/config: `s2mpa01_info` stores shared ramp delays for groups of bucks; `get_ramp_delay()` compresses microvolt-per-microsecond inputs into 2-bit hardware encoding; `s2mpa01_set_ramp_delay()` updates shared ramp registers with coupling between BUCK1/6, 2/4, and 8/9/10; descriptor macros define large static rail tables.
- Dependencies/integration/risk notes: platform child of Samsung MFD, using `iodev->regmap_pmic`; integration is straightforward registration loop in `s2mpa01_pmic_probe()`; main study risk is hardware coupling hidden in software grouping, where changing one rail’s ramp may silently change another rail’s effective timing.

## `sources/bpf-next/drivers/regulator/s2mps11.c`
- Purpose: multi-PMIC Samsung regulator driver handling a wide family (`S2MPG10/11`, `S2MPS11/13/14/15`, `S2MPU02/05`) in one source file.
- Key symbols/config: `s2mps11_info` stores device type, shared ramp settings, and suspend-state bitmap; `s2mpg10_regulator_desc` extends `regulator_desc` with external-control metadata; large macro blocks generate per-family descriptor arrays, including linear ranges, ramp tables, and alternate ops arrays for standard vs external-control rails.
- Dependencies/integration/risk notes: depends heavily on Samsung MFD headers, DT bindings, regmap, GPIO descriptors, and regulator parse callbacks; `s2mps11_pmic_probe()` selects the correct descriptor set by `platform_device_id`, duplicates S2MPG1x descriptors so DT parsing can mutate them, then post-processes external-control rails with `s2mps11_handle_ext_control()`; biggest risks are complexity and hidden cross-coupling: shared ramp registers across multiple bucks, DT-driven mutation of descriptor ops via pointer arithmetic (`++desc.ops`), family-specific suspend semantics, and a very large macro surface that is easy to misconfigure.

## `sources/bpf-next/drivers/regulator/s5m8767.c`
- Purpose: Samsung S5M8767 PMIC regulator driver with unusually rich support for op-modes, GPIO-driven DVS on BUCK2/3/4, and optional external GPIO control of BUCK9.
- Key symbols/config: `s5m8767_info` tracks opmodes, ramp settings, DVS selector tables, GPIO arrays, and current DVS index; `s5m8767_get_register()` and `s5m8767_get_vsel_reg()` map logical regulator IDs to hardware registers depending on rail and DVS mode; DT parsing reads regulator nodes, op_mode, external-control GPIOs, DVS voltage tables, default DVS index, and ramp-enable flags.
- Dependencies/integration/risk notes: integrates as platform child of Samsung MFD and mutates a global `regulators[]` array at probe time before registration; risks are significant because probe-time writes assume valid platform data, GPIO-DVS tables are searched linearly without bounds checks in `s5m8767_set_voltage_sel()`, and the shared mutable descriptor array would be fragile if multiple instances ever existed concurrently.

## `sources/bpf-next/drivers/regulator/sc2731-regulator.c`
- Purpose: Spreadtrum SC2731 regulator driver exposing 3 buck and 14 LDO rails via simple regmap-backed linear regulators.
- Key symbols/config: `SC2731_REGU_LINEAR` macro defines each rail with inverted enable semantics (`enable_is_inverted = true`, `enable_val = 0`); `sc2731_regulator_unlock()` writes `SC2731_WR_UNLOCK_VALUE` to `SC2731_PWR_WR_PROT` before registration; voltage ranges are fixed per descriptor from hardcoded register/mask constants.
- Dependencies/integration/risk notes: platform driver gets parent regmap via `dev_get_regmap()` and registers all rails in a loop; integration is minimal and there is no per-rail custom logic beyond descriptors; main risks are reliance on the one-time unlock write succeeding and the absence of fault/status handling despite many raw register definitions.

## `sources/bpf-next/drivers/regulator/scmi-regulator.c`
- Purpose: virtual regulator driver that projects SCMI Voltage Protocol domains into Linux regulator devices.
- Key symbols/config: `scmi_regulator` stores SCMI domain ID plus dynamically built `regulator_desc`; three ops sets cover fixed, linear, and discrete-voltage domains; `scmi_regulator_common_init()` queries SCMI voltage domain info, rejects negative-voltage domains, and configures mappings from `scmi_voltage_info`.
- Dependencies/integration/risk notes: depends on `scmi_protocol.h`, DT `regulators` child nodes with `reg`, and regulator core helpers; probe walks DT children, associates them to SCMI domain numbers, then only registers domains that both exist in firmware and initialize cleanly; notable risks are silent skipping of invalid/unsupported domains, global static `voltage_ops`, and dependence on SCMI protocol guarantees for segmented domains.

## `sources/bpf-next/drivers/regulator/sky81452-regulator.c`
- Purpose: tiny platform regulator driver for a single SKY81452 output rail (`LOUT`).
- Key symbols/config: one static descriptor uses two linear ranges to model 4.5V–8.0V and 9V–24V-style selector space, with `SKY81452_REG1` enable bit and `SKY81452_REG3` voltage selection bits; all behavior is delegated to regulator regmap helpers.
- Dependencies/integration/risk notes: parent device must provide the regmap via `dev_get_drvdata(dev->parent)` and optional init data via platform data; integration is simple one-regulator registration; risk is mostly environmental, since the driver assumes parent data plumbing instead of fetching a regmap explicitly.

## `sources/bpf-next/drivers/regulator/slg51000-regulator.c`
- Purpose: Dialog/Renesas SLG51000 multi-LDO I2C regulator driver with dynamic per-LDO voltage range discovery and IRQ-based fault notification.
- Key symbols/config: `slg51000` owns regmap, per-rail descriptors/devices, optional chip-select GPIO, and IRQ; access tables in `slg51000_regmap_config` tightly constrain readable/writeable/volatile registers; `slg51000_regulator_init()` reads `MINV/MAXV` metadata and mode bits to specialize each descriptor, including converting LDO5/6 into switch-only regulators when bypass mode is fused/configured.
- Dependencies/integration/risk notes: depends on companion header constants, `i2c`, `regmap`, regulator core, GPIO, and threaded IRQ handling; integration includes `slg51000_irq_handler()` issuing over-current and over-temp notifier events and `slg51000_clear_fault_log()` reading persistent fault flags; key risks are heavy dependence on device-programmed register metadata, silent descriptor mutation from static `regls_desc`, and IRQ logic that treats status/mask layouts as fixed across LDO blocks.

## `sources/bpf-next/drivers/regulator/slg51000-regulator.h`
- Purpose: register map and bitfield definition header for the SLG51000 driver.
- Key symbols/config: defines the full 16-bit register address space used by the C driver, including SYSCTL, GPIO, LUT/MUX, power-sequencer, per-LDO config/event blocks, OTP, and global locks; bitfield macros give masks/shifts for status, fault, IRQ, voltage range, bypass mode, and lock bits.
- Dependencies/integration/risk notes: this header is the ABI contract between driver logic and hardware register layout; the `.c` file depends on names like `SLG51000_SEL_VRANGE_MASK`, `SLG51000_EVT_ILIM_FLAG_MASK`, and `SLG51000_SYSCTL_MATRIX_CONF_A`; study risk is maintenance drift, because incorrect register constants or masks would silently corrupt dynamic descriptor initialization and IRQ decoding.

## `sources/bpf-next/drivers/regulator/spacemit-p1.c`
- Purpose: regulator driver for the SpacemiT P1 PMIC, exposing 6 bucks, 4 ALDOs, and 7 DLDOs.
- Key symbols/config: one shared `p1_regulator_ops` with linear-range voltage listing and regmap-backed enable/set/get; macros derive register layout from simple 3-byte-per-rail spacing (`P1_ENABLE_REG()`), with separate selector masks/ranges for bucks and LDOs; comments document reserved selector values for sleep/suspend semantics but the driver itself only models normal voltage space.
- Dependencies/integration/risk notes: platform driver relies on parent PMIC-owned regmap by setting `config.dev = dev->parent` and not supplying `config.regmap`; integration is a plain registration loop over static descriptors; risk is descriptor-only modeling of special selector meanings, which may matter for suspend behavior outside this file.

## `sources/bpf-next/drivers/regulator/stm32-booster.c`
- Purpose: ST booster regulator driver for two hardware variants: STM32H7 and STM32MP1.
- Key symbols/config: two descriptors share the same fixed 3.3V rail but differ in enable implementation; H7 uses normal regmap bit update on `STM32H7_SYSCFG_PMCR`, while MP1 writes dedicated set/clear registers through custom `enable`/`disable` callbacks.
- Dependencies/integration/risk notes: probe obtains a syscfg regmap from DT phandle `st,syscfg`, selects variant descriptor via `of_match` `.data`, and registers a single regulator with DT init data; risk is low, mostly centered on correct syscon phandle wiring and the fact that `is_enabled` for MP1 still reads `enable_reg` from the set register descriptor.

## `sources/bpf-next/drivers/regulator/stm32-pwr.c`
- Purpose: MMIO-backed regulator driver for STM32 PWR internal rails `reg11`, `reg18`, and `usb33`.
- Key symbols/config: `stm32_pwr_reg` stores mapped base plus per-rail ready bit; custom enable/disable callbacks manipulate `REG_PWR_CR3` and poll either ready or enable state with 20ms timeout; descriptors are fixed-voltage, enable-only regulators.
- Dependencies/integration/risk notes: platform probe maps one memory resource and allocates one small private struct per regulator before registration; integration is local to the SoC PWR block, with no regmap layer; main risks are polling semantics tied to register behavior and repeated allocation/config reuse inside the loop.

## `sources/bpf-next/drivers/regulator/stm32-vrefbuf.c`
- Purpose: STM32 VREFBUF regulator driver exposing the on-chip reference buffer as a switchable selectable-voltage regulator.
- Key symbols/config: `stm32_vrefbuf` stores MMIO base, clock, and device; voltage table has four fixed outputs selected by `STM32_VRS`; enable clears high-impedance, sets `STM32_ENVR`, and polls `STM32_VRR`; runtime PM and clock gating are wrapped around every operation.
- Dependencies/integration/risk notes: probe sets up runtime PM autosuspend, prepares the peripheral clock, and registers the regulator with explicit unregister path in `remove`; integration relies on direct MMIO plus runtime PM rather than regmap; risks include the non-devm `regulator_register()`/`regulator_unregister()` lifecycle, timing assumptions in the startup poll, and repeated pm-runtime round-trips in simple getters/setters.

## `sources/bpf-next/drivers/regulator/stpmic1_regulator.c`
- Purpose: STPMIC1 PMIC regulator driver covering bucks, LDOs, VREF_DDR, boost, and power-switch outputs, with mask-reset and over-current support.
- Key symbols/config: `stpmic1_regulator_cfg` wraps `regulator_desc` plus mask-reset and ICC register metadata; large descriptor macros encode rail-specific linear ranges, bypass for `LDO3`, fixed outputs for `LDO4`/boost/switches, buck mode mapping, pull-down, and active discharge; `stpmic1_set_icc()` currently supports only enabling protection mode, not configurable current limits.
- Dependencies/integration/risk notes: integrates with parent `stpmic1` MFD/regmap, DT `of_regulator_match()`, and optional IRQ per regulator for over-current notifications; registration additionally applies `st,mask-reset` DT property and threaded IRQ handlers; risks are policy limitations in OCP handling, reliance on many hardware macros from `stpmic1.h`, and strict ordering between `stpmic1_matches[]` and `stpmic1_regulator_cfgs[]`.

## `sources/bpf-next/drivers/regulator/stw481x-vmmc.c`
- Purpose: single-rail VMMC regulator driver for STw4810/STw4811.
- Key symbols/config: static voltage table of eight selector values; descriptor uses `STW_CONF1` for both enable and voltage selection, with `enable_mask` including both `PDN_VMMC` and `MMC_LS_STATUS`; probe first clears `STW_CONF2_VMMC_EXT` to disable external VMMC source.
- Dependencies/integration/risk notes: platform driver consumes `struct stw481x *` from platform data and uses its `regmap`; integration is narrow and DT-compatible via `of_get_regulator_init_data()`; risk is that the external/internal source handoff is hard-coded at probe, so board-specific expectations must match this behavior.

## `sources/bpf-next/drivers/regulator/sun20i-regulator.c`
- Purpose: Allwinner D1 internal system LDO driver for two rails backed by a syscon register block.
- Key symbols/config: `sun20i_d1_system_ldo_list_voltage()` customizes `regulator_list_voltage_linear()` to handle non-integral 13.333mV steps by explicit rounding; two descriptors (`ldoa`, `ldob`) share one control register with different masks; `sun20i_regulator_get_regmap()` preserves backward compatibility by trying both `syscon_node_to_regmap()` and parent `dev_get_regmap()`.
- Dependencies/integration/risk notes: platform driver selects descriptor set from `of_match` data and registers both rails using a shared regmap; integration is descriptor-driven with no enable support in this file; main study point is the custom voltage arithmetic, since any off-by-one there would misreport the hardware’s fractional step grid.

## `sources/bpf-next/drivers/regulator/sy7636a-regulator.c`
- Purpose: regulator child driver for SY7636A, exposing a `vcom` rail and coordinating required GPIOs/regulators around an EPD power chip.
- Key symbols/config: `sy7636a_data` stores parent regmap plus `pgood`, `enable`, and `vcom-en` GPIOs; `sy7636a_get_vcom_voltage_op()` reconstructs a multi-register VCOM setting from low/high adjust registers; status is reported from the `pgood_gpio` rather than a PMIC status register.
- Dependencies/integration/risk notes: platform child depends on parent MFD regmap, optional upstream `vin` regulator via `devm_regulator_get_enable_optional()`, and GPIO descriptors; probe also zeroes `SY7636A_REG_POWER_ON_DELAY_TIME`; risks include sparse regulator ops (no set_voltage path), dependence on parent/GPIO sequencing, and status semantics that reflect external power-good wiring instead of direct regulator state.

## `sources/bpf-next/drivers/regulator/sy8106a-regulator.c`
- Purpose: I2C driver for Silergy SY8106A voltage regulator, mainly to ensure I2C-controlled voltage mode is active and then expose voltage selection.
- Key symbols/config: descriptor models a 680mV–1950mV linear range in 10mV steps, with conservative `ramp_delay = 200`; probe requires DT property `silergy,fixed-microvolt`, checks bounds, reads `SY8106A_REG_VOUT1_SEL`, and if `SY8106A_GO_BIT` is unset, writes a selector derived from that fixed voltage plus `GO_BIT`.
- Dependencies/integration/risk notes: uses plain `i2c` + `regmap`; integration is unusual because enable/disable is deliberately unsupported and the fixed-voltage DT property is used only for one-time hardware programming at probe; risk is that the driver assumes a safe default selector write when enabling I2C control, and later runtime voltage changes may not match the original board expectation.

## `sources/bpf-next/drivers/regulator/sy8824x.c`
- Purpose: family driver for SY8824C/SY8824E/SY20276/SY20278 buck regulators with variant-specific register layout and voltage ranges.
- Key symbols/config: `sy8824_config` parameterizes voltage register, mode register, enable register, linear range, and regmap configuration; `sy8824_set_mode()/get_mode()` toggle the hardware `MODE` bit between `REGULATOR_MODE_FAST` and `NORMAL`; probe chooses config from OF/I2C match data and builds one descriptor dynamically.
- Dependencies/integration/risk notes: depends on DT init data and I2C regmap; the driver keeps only one generic regulator named `sy8824-reg`; risks are limited but include generic naming across variants and descriptor construction that derives `vsel_mask` from `vsel_count - 1`, which assumes power-of-two selector count.

## `sources/bpf-next/drivers/regulator/sy8827n.c`
- Purpose: I2C driver for SY8827N regulator, supporting two hardware voltage-selector banks and optional external enable GPIO.
- Key symbols/config: `sy8827n_device_info` stores chosen `vsel_reg` (`VSEL0` or `VSEL1`) based on DT property `silergy,vsel-state-high`; ops support voltage changes, enable/disable, and FAST/NORMAL mode through the selected bank register; regmap marks only `SY8827N_PGOOD` volatile.
- Dependencies/integration/risk notes: integrates through I2C, DT regulator init data, and optional `enable` GPIO; probe registers a single dynamic descriptor named `sy8827n-reg`; main risks are bank-selection ambiguity if DT does not match board strapping and the fact that `en_gpio` is acquired but not otherwise referenced by driver logic beyond regulator core ownership.
