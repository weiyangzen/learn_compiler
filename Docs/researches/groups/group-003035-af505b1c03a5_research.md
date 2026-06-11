## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-spmi-gpio.c`
Purpose: Qualcomm SPMI PMIC GPIO pinctrl+gpio+IRQ driver. It discovers per-pin capabilities from PMIC subtype registers, exposes pins as single-pin pinctrl groups, supports Qualcomm-specific pinconf options, and wires child GPIO IRQs into the parent SPMI interrupt domain.

Important symbols/configuration:
- `struct pmic_gpio_pad` is the software shadow for each pin: enable state, direction, output level, pull, drive, mux function, analog/DTEST selections.
- `pmic_gpio_bindings[]` adds DT pinconf keys like `qcom,pull-up-strength`, `qcom,drive-strength`, `qcom,atest`, `qcom,analog-pass`, `qcom,dtest-buffer`.
- `pmic_gpio_set_mux()` and `pmic_gpio_config_set()` are the main hardware programming paths; both rewrite PMIC mode/output/pull/VIN/DTEST/enable registers.
- `pmic_gpio_populate()` reads PMIC type/subtype/register state at probe time and derives capabilities such as `lv_mv_type`, `have_buffer`, `num_sources`.
- `pmic_gpio_of_match[]` is effectively the supported PMIC inventory and pin-count database.

Dependencies/integration:
- Uses Linux pinctrl, pinmux, pinconf, gpiolib, gpio-irqchip, regmap, OF IRQ, and SPMI parent device data.
- IRQ integration is hierarchical: child GPIO hwirq is offset by `pid_base`, parent fwspec is four-cell with `usid`, `parent_hwirq`, reserved zero, and trigger type.
- Device tree compatibility drives `npins`; `"reg"` provides the PMIC peripheral base.

Risks:
- `pmic_gpio_populate()` unconditionally sets `pad->is_enabled = true` instead of decoding `PMIC_GPIO_REG_EN_CTL`; the software cache can diverge from hardware-disabled pins.
- `pmic_gpio_direction_output()` only sets `PIN_CONFIG_LEVEL`; if input was previously enabled the pin can remain bidirectional because `input_enabled` is not cleared.
- `pmic_gpio_config_set()` only ever sets `analog_pass = true`; there is no visible path to clear it through a later config update.
- Error text in `pmic_gpio_set_mux()` says `"LV/MV subtype doesn't have func3/func4"` inside the `!pad->lv_mv_type` branch, which reads backward and can mislead debugging.

Study notes:
- Non-LV/MV and LV/MV subtypes use different register encodings for mux and DTEST, so the function index remapping in `pmic_gpio_set_mux()` and debug-show logic matters.
- The driver treats every pin as both a pinctrl group and a gpiochip line, with optional legacy `gpiochip_add_pin_range()` fallback when `gpio-ranges` is absent.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-spmi-mpp.c`
Purpose: Qualcomm SPMI PMIC MPP driver for multi-purpose pins that can operate in digital, analog, or current-sink modes, while also acting as GPIOs and IRQ sources.

Important symbols/configuration:
- `struct pmic_mpp_pad` tracks live mode, power source, AMUX routing, analog output level, pullup, sink drive strength, paired mode, and DTEST selection.
- `pmic_mpp_bindings[]` adds custom DT pinconf keys `qcom,amux-route`, `qcom,analog-level`, `qcom,dtest`, and `qcom,paired`.
- `pmic_mpp_write_mode_ctl()` centralizes encoding of mode + selector + output enable into `PMIC_MPP_REG_MODE_CTL`.
- `pmic_mpp_populate()` decodes subtype capabilities, mode, selector, pullup, AMUX, sink, and AOUT state from hardware.
- `pmic_mpp_of_match[]` is the supported PMIC/pin-count table.

Dependencies/integration:
- Built on pinctrl/pinmux/pinconf/gpiolib/regmap plus hierarchical GPIO IRQ support.
- Parent IRQ mapping is fixed to `child_hwirq + 0xc0`, unlike the GPIO driver’s `pid_base`-derived mapping.
- Probe pulls `"reg"` from DT, gets pin count from OF match `.data`, then registers both pinctrl and gpiochip views.

Risks:
- `pmic_mpp_populate()` decodes DTEST with `pad->dtest = sel + 1` when `sel >= PMIC_MPP_SELECTOR_DTEST_FIRST`; encode path uses `DTEST_FIRST + dtest - 1`, so decode is visibly inconsistent.
- `pmic_mpp_direction_output()` ignores its `val` argument; it sets output mode but does not update `pad->out_value`.
- `BUG_ON(npins > ARRAY_SIZE(pmic_mpp_groups))` makes bad match data fatal instead of gracefully failing probe.
- Similar to the GPIO driver, config updates are stateful/sticky; partial config writes can preserve earlier `input_enabled`, `paired`, or `dtest` choices unless explicitly changed.

Study notes:
- This driver’s “function” is coarse (`digital`, `analog`, `sink`); sub-modes like paired mode and DTEST are encoded as pinconf state rather than separate pinmux functions.
- Debug output is useful because it prints the effective mixed-mode state that is otherwise spread across several registers.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ssbi-gpio.c`
Purpose: Qualcomm PM8xxx SSBI GPIO driver using legacy banked register programming. It exposes GPIOs as pinctrl groups with Qualcomm-specific pull/drive controls and hierarchical IRQ support.

Important symbols/configuration:
- `struct pm8xxx_pin_data` shadows the banked register state: power source, input/output mode, open-drain, bias, drive strength, disable, mux function, inversion.
- `pm8xxx_read_bank()` / `pm8xxx_write_bank()` implement the bank-select protocol; every logical pin spans banks 0..5.
- `pm8xxx_pin_config_set()` batches changed banks via a local bitmask and writes only affected banks.
- `pm8xxx_pin_populate()` reconstructs pin state from banked hardware registers at probe time.
- Custom pinconf params are `qcom,drive-strength` and `qcom,pull-up-strength`.

Dependencies/integration:
- Uses regmap from the parent SSBI PMIC, Linux pinctrl/gpiolib/of-irq APIs, and parent IRQ domain wiring with a fixed `+0xc0` parent offset.
- Compatibility data supplies pin count; register addresses are fixed from `SSBI_REG_ADDR_GPIO_BASE`.

Risks:
- Several write paths ignore hardware write failures: `pm8xxx_pinmux_set_mux()`, `pm8xxx_gpio_direction_input()`, and `pm8xxx_gpio_direction_output()` always return success.
- `pm8xxx_pin_config_set()` also ignores return values from `pm8xxx_write_bank()`, so configuration errors may be silent.
- State is partially sticky: config operations flip fields on and off, but mux/inversion updates are not driven through the same bank-mask path.
- GPIO input reads depend on `chip->to_irq()` plus `irq_get_irqchip_state()`; if IRQ mapping is unavailable, `.get()` cannot read live input state.

Study notes:
- The implementation is bank-centric rather than register-field-centric; understanding banks 0..5 is key to tracing behavior.
- Physical GPIO numbering is 1-based in DT/IRQ translation and 0-based internally.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ssbi-mpp.c`
Purpose: Qualcomm PM8xxx SSBI MPP driver for legacy multipurpose pins. It maps each pin into digital, analog, or sink modes and reuses the gpiochip interface for simple input/output access.

Important symbols/configuration:
- `struct pm8xxx_pin_data` stores the logical mode plus mode-specific knobs: paired, DTEST, AMUX, analog output level, sink drive strength, pullup.
- `pm8xxx_mpp_update()` is the core encoder: it translates software state into the single SSBI MPP register’s `type`, `level`, and `ctrl` fields.
- `pm8xxx_pin_populate()` is the reverse decoder used during probe.
- Custom pinconf params are `qcom,amux-route`, `qcom,dtest`, `qcom,analog-level`, and `qcom,paired`.
- `pm8821_mpp_child_to_parent_hwirq()` special-cases IRQ offset `+24`; others use `+0x80`.

Dependencies/integration:
- Depends on regmap-backed parent PMIC access, pinctrl/gpiolib, DT matching, and hierarchical IRQ plumbing.
- Unlike the SPMI MPP driver, most hardware state is compressed into one register per pin, so mode transitions are encoded in `pm8xxx_mpp_update()` rather than spread across several registers.

Risks:
- `pm8xxx_mpp_direction_output()` ignores its `value` argument and only reapplies cached `output_value`.
- `pm8xxx_mpp_direction_input()` sets `input = true` for digital mode without clearing `output`, so prior output state can leave the pin bidirectional.
- In analog mode, `pm8xxx_mpp_direction_input()` sets both `input` and `output`, but `pm8xxx_mpp_update()` treats any analog pin with `output` set as analog output; that looks internally inconsistent.
- `pm8xxx_pin_populate()` decodes `PM8XXX_MPP_TYPE_DTEST_OUTPUT` with `pin->dtest = ctrl` for `ctrl >= 1`, while encode uses `ctrl = dtest - 1`; first DTEST value is not round-tripped.

Study notes:
- This file is compact but stateful: config setters mostly mutate cached booleans/fields and rely on one later re-encode step.
- Debug output is mode-specific and a good guide to intended semantics.

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-x1e80100.c`
Purpose: SoC data file for the Qualcomm X1E80100 TLMM controller. It declares every pin, group, mux function, wake-IRQ mapping, and the register layout consumed by the shared `pinctrl-msm` core.

Important symbols/configuration:
- `PINGROUP`, `SDC_QDSD_PINGROUP`, and `UFS_RESET` macros define the per-group register geometry and bit positions expected by `pinctrl-msm`.
- `x1e80100_pins[]` enumerates 242 descriptors: GPIOs `0..237` plus `UFS_RESET`, `SDC2_CLK`, `SDC2_CMD`, and `SDC2_DATA`.
- `enum x1e80100_functions`, the `*_groups[]` arrays, `x1e80100_functions[]`, and `x1e80100_groups[]` together define the mux database.
- `x1e80100_pdc_map[]` is the GPIO-to-PDC wake IRQ table.
- `x1e80100_pinctrl` passes all of the above to `msm_pinctrl_probe()` and sets `.egpio_func = 9`.

Dependencies/integration:
- Entirely data-driven on top of `pinctrl-msm.h`/`msm_pinctrl_probe()`.
- Bound via `"qcom,x1e80100-tlmm"` and registered early with `arch_initcall`.
- `ngpios = 239` means not every pin descriptor is a normal GPIO line; special-function-only pads are still present as groups.

Risks:
- The file is hand-maintained, very large, and index-sensitive; group ordering must stay aligned with pin numbers and function group lists.
- Wake IRQ support is intentionally disabled: `.nwakeirq_map = 0` with a TODO that enabling PDC currently breaks GPIO interrupts.
- A large number of groups are dummy `_` slots, so table-edit regressions are easy to introduce and hard to review mechanically.

Study notes:
- This is mostly declarative ABI for the generic Qualcomm TLMM core. The key thing to study is how `PINGROUP()` encodes register offsets/bit locations, not just the function names.
- Special groups (`UFS_RESET`, `SDC_QDSD_PINGROUP`) show how nonstandard pads are represented without full GPIO interrupt support.

## `sources/bpf-next/drivers/pinctrl/qcom/tlmm-test.c`
Purpose: KUnit-based hardware validation for Qualcomm TLMM interrupt handling. It toggles a chosen GPIO by directly rewriting TLMM pull bits and checks interrupt counts for edge/level/hardirq/threaded cases.

Important symbols/configuration:
- Module params: `gpio` selects the test pin; `name` selects a TLMM `reg-names` region, defaulting to `"default_region"`.
- `tlmm_suite` holds the mapped TLMM base, target pin register, mapped IRQ, and precomputed register values for forced-low/high bias.
- `struct tlmm_test_priv` carries per-test counters and scripted hardirq/threaded actions using `TLMM_TEST_*` bit flags.
- `tlmm_test_intr_fn()` and `tlmm_test_intr_thread_fn()` can both count, drive the line, and schedule follow-up toggles.
- `tlmm_of_match[]` currently allows only `qcom,sc8280xp-tlmm` and `qcom,x1e80100-tlmm`.

Dependencies/integration:
- Uses KUnit, OF address/IRQ helpers, direct MMIO (`readl`/`writel`), and Linux IRQ APIs.
- The test bypasses the pinctrl and gpiolib configuration layers after initial IRQ mapping; it directly edits the TLMM register for one pin using hardcoded pull-field semantics.

Risks:
- Hardware-dependent and non-hermetic: it requires an unused, non-connected GPIO and mutates a live TLMM register on the running system.
- The assumptions `TLMM_REG_SIZE = 0x1000`, `MSM_PULL_DOWN = 1`, and `MSM_PULL_UP = 3` are only guarded by the allowlist comment, not probed dynamically.
- `suite_init` fails entirely if the requested GPIO or region is wrong; there is no skip path for unsupported hardware.
- Because the line is driven by pull configuration rather than an external source, behavior may depend on board leakage or bias environment.

Study notes:
- This is more of a board-level regression test than a pure unit test.
- The test matrix is a good summary of expected TLMM interrupt semantics: silent line, explicit edge/level pulses, chained retriggers from handler/thread, and delivery after `disable_irq()`.

## `sources/bpf-next/drivers/pinctrl/realtek/Kconfig`
Purpose: Build-time configuration for Realtek DHC pinctrl support.

Important symbols/configuration:
- `PINCTRL_RTD` is the core driver switch; it depends on `ARCH_REALTEK` and selects `PINMUX`, `GENERIC_PINCONF`, and `REGMAP_MMIO`.
- `PINCTRL_RTD1619B`, `PINCTRL_RTD1319D`, `PINCTRL_RTD1315E`, and `PINCTRL_RTD1625` are per-SoC frontend drivers layered on `PINCTRL_RTD`.
- All options default to `y`, so these drivers come in automatically on matching Realtek builds.

Dependencies/integration:
- The per-SoC drivers are thin wrappers over the common `pinctrl-rtd` core built by `CONFIG_PINCTRL_RTD`.

Risks:
- Defaults-to-`y` on every SoC variant increases the chance of unused built-in code on generic Realtek configs, though that is typical for arch-local drivers.
- Only `RTD1625` has a help text block; the others rely on naming clarity alone.

Study notes:
- This file establishes the split between one reusable core and multiple SoC-specific descriptor objects.

## `sources/bpf-next/drivers/pinctrl/realtek/Makefile`
Purpose: Object build map for the Realtek DHC pinctrl drivers.

Important symbols/configuration:
- `pinctrl-rtd.o` is the common core behind all variants.
- Each per-SoC object is independently controlled by its corresponding `CONFIG_PINCTRL_RTD*` symbol.

Dependencies/integration:
- The layout matches `Kconfig`: one shared implementation file and separate SoC descriptor/provider files.

Risks:
- None visible beyond the normal requirement that Kconfig symbols and object names stay in sync.

Study notes:
- This file confirms the expected compilation unit split: reusable engine in `pinctrl-rtd.c`, SoC tables elsewhere.

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd.c`
Purpose: Common Realtek DHC pinctrl engine. It implements generic group/function enumeration, mux programming, pinconf writes through regmap/MMIO, and suspend/resume register save-restore for SoC-specific descriptor tables.

Important symbols/configuration:
- `struct rtd_pinctrl` holds device state, descriptor pointers, MMIO base, regmap wrapper, and suspend snapshots.
- `rtd_pinctrl_ops`, `rtd_pinmux_ops`, and `rtd_pinconf_ops` are the core pinctrl interfaces.
- `rtd_pconf_parse_conf()` is the key config translator for generic pinconf plus custom params `RTD_DRIVE_STRENGH_P`, `RTD_DRIVE_STRENGH_N`, `RTD_DUTY_CYCLE`, and `RTD_HIGH_VIL`.
- `rtd_pinctrl_set_one_mux()` uses `regmap_update_bits()` against per-pin mux descriptors; `gpio_request_enable` hardwires function `"gpio"`.
- `realtek_pinctrl_suspend()` / `resume()` save and restore specified register ranges from `info->pin_range`.

Dependencies/integration:
- Relies entirely on SoC-provided `struct rtd_pinctrl_desc` tables from companion files and on Linux pinctrl/pinconf/regmap/MMIO helpers.
- `devm_regmap_init_mmio()` wraps the same MMIO resource also stored as `base`, enabling both regmap updates and direct debug reads.
- The PM ops are exported for reuse by SoC frontend drivers.

Risks:
- `rtd_pconf_parse_conf()` has several visible encoding issues:
  - `PIN_CONFIG_SLEW_RATE` computes `set_val` but writes `val = arg << sr_off`, so raw microsecond-like input values are shifted directly.
  - `RTD_HIGH_VIL` sets `val = 1` instead of `BIT(hvil_off)`, which only works if the field is bit 0.
  - `RTD_DUTY_CYCLE` uses `config_desc->reg_offset` instead of `sconfig_desc->reg_offset`.
- Descriptor lookups index `muxes[pin]` and `configs[pin]` directly by pin number, so tables must be densely aligned with pin numbering.
- `rtd_pin_config_get()` is effectively unimplemented and always returns `-ENOTSUPP`, so pinconf is write-only from the API perspective.
- `rtd_pinctrl_set_one_mux()` silently returns success when a pin has no mux descriptor (`NULL`/unsupported pin), which can hide incomplete SoC data.

Study notes:
- The code is descriptor-driven; understanding the companion header structures is more important than the control flow.
- Suspend/resume only saves ranges explicitly listed in `pin_range`, not the full pinctrl space.

## `sources/bpf-next/drivers/pinctrl/realtek/pinctrl-rtd.h`
Purpose: Shared descriptor schema and helper macros for Realtek pinctrl SoC definitions.

Important symbols/configuration:
- Descriptor types split responsibilities cleanly:
  - `rtd_pin_group_desc` and `rtd_pin_func_desc` define pinctrl-facing groups/functions.
  - `rtd_pin_desc` and `rtd_pin_mux_desc` describe per-pin mux registers and encodings.
  - `rtd_pin_config_desc` and `rtd_pin_sconfig_desc` describe standard and special config bitfields.
  - `rtd_pin_range` / `rtd_reg_range` describe suspend-save register windows.
- `NA` is the sentinel for unsupported offsets; `PADDRI_4_8` and `PADDRI_2_4` encode drive-strength field semantics.
- Macros like `RTK_PIN_MUX`, `RTK_PIN_CONFIG`, `RTK_PIN_CONFIG_V2`, `RTK_PIN_CONFIG_I2C`, `RTK_PIN_SCONFIG`, and `RTK_PIN_FUNC` make SoC tables concise.
- `rtd_pinctrl_probe()` and `realtek_pinctrl_pm_ops` are the exported common entry points.

Dependencies/integration:
- Frontend SoC drivers are expected to instantiate a `struct rtd_pinctrl_desc` and hand it to `rtd_pinctrl_probe()`.

Risks:
- The common code depends on dense array indexing by pin number for `muxes` and `configs`; this header does not enforce that invariant.
- Several fields are raw offsets/mask widths with no validation layer, so bad table data directly becomes bad register writes.

Study notes:
- This header defines the real ABI between SoC-specific Realtek pin tables and the shared engine in `pinctrl-rtd.c`.
- The macros are worth reading alongside `rtd_pconf_parse_conf()` and `rtd_pinctrl_set_one_mux()` because field naming there maps directly onto the parser logic.
