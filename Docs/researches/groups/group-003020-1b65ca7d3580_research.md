## `sources/bpf-next/drivers/pinctrl/pinctrl-keembay.c`
- Purpose: Intel Keem Bay pinctrl + pinmux + GPIO + GPIO IRQ driver. It owns a large static per-pin mux table (`keembay_pins`), exposes one pin group per pin, builds global pin functions dynamically, and registers a gpiochip with chained parent IRQ handling.
- Important symbols/config: register offsets and bitfields (`KEEMBAY_GPIO_*`), `struct keembay_pinctrl`, `struct keembay_gpio_irq`, `keembay_set_mux()`, pinconf helpers for pull/drive/slew/Schmitt, and the inversion workaround (`keembay_gpio_invert()`) used to emulate falling-edge / low-level triggers the IP lacks natively.
- Dependencies/integration: Linux generic pinctrl/pinmux/pinconf helpers, `gpio_chip`, platform MMIO resources 0/1, optional parent IRQs from `platform_get_irq_optional()`, and DT property `ngpios`. Probe order is pinctrl register -> groups -> functions -> gpiochip.
- Risks/study notes: `keembay_gpio_restore_default()` appears wrong (`val &= FIELD_PREP(..., 0)` clears the whole register, not just invert bits); `keembay_gpio_irq_enable()` calls `keembay_find_free_slot(kpc, src)` before checking `src < 0`; the driver uses `keembay_pins` directly instead of `kpc->soc->pins` in several places, weakening SoC-data abstraction.

## `sources/bpf-next/drivers/pinctrl/pinctrl-lantiq.c`
- Purpose: generic Lantiq pinctrl core shared by SoC-specific drivers. It provides group/function enumeration, DT parsing, mux validation, and registration glue around a SoC-supplied `ltq_pinmux_info`.
- Important symbols/config: `ltq_pctrl_ops`, `ltq_pmx_ops`, DT parser helpers around `lantiq,pins`, `lantiq,groups`, `lantiq,function`, and config packing via `LTQ_PINCONF_PACK`; mux matching is done by `match_mfp()`, `match_mux()`, and `match_group_mux()`.
- Dependencies/integration: depends on `pinctrl-lantiq.h` data tables and a SoC callback `apply_mux()`. `ltq_pinctrl_register()` fills `pctlops`/`pmxops` into the caller’s `pinctrl_desc` and binds the `ltq_pinmux_info` as drvdata.
- Risks/study notes: DT map construction allocates per-entry config arrays with `kmemdup()` but does not visibly NULL-check them; `ltq_pmx_set()` passes the matched MFP-table index to `apply_mux()`, which is a subtle contract and not the raw pin number.

## `sources/bpf-next/drivers/pinctrl/pinctrl-lantiq.h`
- Purpose: shared interface/header for Lantiq pinctrl implementations. It defines the SoC description structs, config-packing helpers, and the registration API.
- Important symbols/config: `struct ltq_pinmux_info` is the central contract; it carries pad tables, MFP tables, groups, functions, DT-readable config parameters, optional EXIN/clock data, and the `apply_mux()` callback. `LTQ_PINCONF_PACK/UNPACK_*` encode params into 16-bit arg / 16-bit param fields.
- Dependencies/integration: includes core pinctrl headers and `core.h`; meant to be filled by SoC-specific platform drivers and consumed by `pinctrl-lantiq.c`.
- Risks/study notes: packed pinconf arguments are effectively limited to 16 bits; `apply_mux()`’s `pin` argument must match the generic core’s expectations, which in visible code are tied to the MFP-table index path rather than an abstract GPIO namespace.

## `sources/bpf-next/drivers/pinctrl/pinctrl-loongson2.c`
- Purpose: simple Loongson 2 pinctrl/pinmux driver that toggles alternate functions through single register bits. Each muxable peripheral group maps to one enable bit in a shared register block.
- Important symbols/config: `struct loongson2_pmx_group`, `loongson2_pmx_groups[]`, `loongson2_pmx_functions[]`, `loongson2_pmx_set_mux()`, and the macros `PMX_GROUP`, `SPECIFIC_GROUP`, `FUNCTION`. Function 0 (`gpio`) clears the group bit; nonzero functions set it.
- Dependencies/integration: platform MMIO resource 0, generic `pinconf_generic_dt_node_to_map_all`, `pinctrl-utils` free-map helper, DT compatible `loongson,ls2k-pinctrl`, and `arch_initcall()` registration.
- Risks/study notes: visible static pin data looks inconsistent: `gpio_pins[]` contains gaps/duplicates (`43`, duplicate `46`) and does not line up cleanly with `loongson2_pctrl_pins[]`; the driver exposes no pinconf ops despite including pinconf headers, so its scope is effectively mux-only.

## `sources/bpf-next/drivers/pinctrl/pinctrl-lpc18xx.c`
- Purpose: NXP LPC18xx/43xx SCU pinctrl driver covering muxing, generic pinconf, analog enable paths, and routing GPIO pins into the pin-interrupt controller.
- Important symbols/config: the large per-pin capability tables built with `LPC_P`/`LPC_N`; function enum/name table; pin-type special cases (`TYPE_HD`, `TYPE_I2C0`, `TYPE_USB1`); custom config `PIN_CONFIG_GPIO_PIN_INT`; and reverse function-to-group map built by `lpc18xx_create_group_func_map()`.
- Dependencies/integration: MMIO SCU resource, input clock enable, `pinconf_generic_dt_node_to_map_pin`, `pinctrl-utils`, built-in platform driver for `nxp,lpc1850-scu`. Each pin is treated as its own pinctrl group.
- Risks/study notes: mux and config writes are mostly unlocked MMIO updates; special analog handling writes fixed config values and separate ENAIO registers; `PIN_CONFIG_GPIO_PIN_INT` is not standard pinconf and directly programs `PINTSEL0/1`, so board DT must match this custom ABI exactly.

## `sources/bpf-next/drivers/pinctrl/pinctrl-max7360.c`
- Purpose: pinctrl subdriver for the MAX7360 MFD, exposing 8 ports plus a special rotary-encoder mode on pins 6 and 7.
- Important symbols/config: `max7360_groups[]` includes single-pin groups and the `ROTARY` group; functions are `gpio`, `pwm`, and `rotary`; `max7360_set_mux()` only touches `MAX7360_REG_GPIOCFG` / `MAX7360_GPIO_CFG_RTR_EN`.
- Dependencies/integration: parent MFD `regmap`, parent DT node reuse via `device_set_of_node_from_dev()`, generic pinctrl/pinmux core, platform subdevice `max7360-pinctrl`.
- Risks/study notes: PWM has no distinct hardware programming path here and is treated the same as GPIO; rotary enable is a single shared bit for pins 6/7, so this file models only the mux aspect, not full per-pin mode policy.

## `sources/bpf-next/drivers/pinctrl/pinctrl-max77620.c`
- Purpose: MAX77620/MAX20024 PMIC pinctrl driver with mux selection, drive/pull pinconf, and custom FPS (Flexible Power Sequencer) configuration for selected GPIOs.
- Important symbols/config: custom DT pinconf params (`maxim,active-fps-*`, `maxim,suspend-fps-*`), one-pin groups in `max77620_pingroups[]`, per-pin cached state in `pin_info[]` and `fps_config[]`, and mux programming through `MAX77620_REG_AME_GPIO`.
- Dependencies/integration: child platform device under MAX77620 MFD, parent `regmap`, parent firmware node reuse, suspend/resume PM hooks that swap active vs suspend FPS settings on GPIO1-3.
- Risks/study notes: only GPIO1-3 support FPS parameters; suspend FPS writes are staged in memory and applied during suspend, not immediately; the mux path relies on function IDs matching hardware enum values, which works in the visible table ordering but is structurally brittle.

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08.c`
- Purpose: common core for MCP23x08/MCP23x17/MCP23x18 GPIO expanders over I2C/SPI. It provides regmap accessors, gpiochip ops, pull-up pinconf, and nested IRQ handling.
- Important symbols/config: register map definitions (`MCP_*`, `IOCON_*`), exported `mcp23x08_regmap` / `mcp23x17_regmap`, gpio ops (`mcp23s08_direction_*`, `mcp23s08_get/set*`), IRQ core (`mcp23s08_irq*`), and shared probe entry `mcp23s08_probe_one()`.
- Dependencies/integration: frontends fill `struct mcp23s08`, `regmap`, IRQ, and `pinctrl_desc.name`, then call `mcp23s08_probe_one()`. Pinctrl support is pinconf-only; `pinctrl_ops` intentionally report no groups.
- Risks/study notes: IRQ handling is subtle because reading `GPIO` clears interrupts and `INTF`/`INTCAP` semantics differ across banks; the code comments explain why it checks more than `INTF`. `reset_gpio` is acquired but not used in visible code.

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08.h`
- Purpose: shared declarations for the MCP23x08/17/18 core and its I2C/SPI frontends.
- Important symbols/config: `struct mcp23s08_info` describes frontend-specific regmap/type/label/ngpio/register shift; `struct mcp23s08` holds runtime GPIO, IRQ, regmap, pinctrl, and reset state; exported regmap configs and `mcp23s08_probe_one()`.
- Dependencies/integration: included by the common core plus transport-specific probe files; ties GPIO, IRQ, and pinctrl state together in one object.
- Risks/study notes: `reg_shift` is a compact but critical knob controlling 8-bit vs 16-bit register addressing behavior; callers must keep it aligned with the selected `regmap_config`.

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08_i2c.c`
- Purpose: I2C transport frontend for the MCP23008/23017/23018 family. It allocates the shared state, selects per-chip metadata, initializes an I2C regmap, and delegates setup to the common core.
- Important symbols/config: `mcp230xx_probe()`, variant descriptors `mcp23008_i2c` / `mcp23017_i2c` / `mcp23018_i2c`, I2C ID table, OF match table, and `subsys_initcall()` registration ordering.
- Dependencies/integration: uses `i2c_get_match_data()`, `devm_regmap_init_i2c()`, and `mcp23s08_probe_one()`. OF compatibles include both current `microchip,*` and deprecated `mcp,*` aliases.
- Risks/study notes: the file is intentionally thin; almost all functional behavior lives in the common core, so debugging transport-independent issues should start there.

## `sources/bpf-next/drivers/pinctrl/pinctrl-mcp23s08_spi.c`
- Purpose: SPI transport frontend for MCP23S08/S17/S18, including the special multi-device-per-chipselect topology these parts support.
- Important symbols/config: custom `regmap_bus` methods prepend the hardware address byte; `microchip,spi-present-mask` selects which address slots are populated; `struct mcp23s08_driver_data` holds up to 8 chips under one SPI device.
- Dependencies/integration: per-chip regmap setup in `mcp23s08_spi_regmap_init()`, then shared initialization through `mcp23s08_probe_one()`. Registered at `subsys_initcall()` time like the I2C frontend.
- Risks/study notes: all populated address slots share the parent SPI IRQ in visible code; `spi-present-mask` is mandatory and validated strictly; populated chips are assigned from the backing array in reverse fill order, which is harmless but non-obvious when tracing memory.

## `sources/bpf-next/drivers/pinctrl/pinctrl-microchip-sgpio.c`
- Purpose: Microchip/Microsemi serial-GPIO controller driver with separate input/output banks, per-pin pinconf level control, GPIO exposure, and optional IRQ support on supported architectures.
- Important symbols/config: `struct sgpio_properties` captures arch-specific register layouts; `sgpio_priv` owns shared controller state; `sgpio_single_shot()` forces immediate output propagation on Ocelot/Sparx5; DT/firmware properties include `microchip,sgpio-port-ranges`, child-bank `ngpios`, and optional IRQ on the input bank.
- Dependencies/integration: uses Ocelot regmap helpers, clock/reset controls, child fwnodes for the two banks, generic pinctrl and gpiochip registration, and chained GPIO IRQ handling for Sparx5-style hardware.
- Risks/study notes: `microchip_sgpio_of_xlate()` uses `>` rather than `>=` on port/bit bounds, so limit values can slip through; `priv->bitcount = ngpios / 32` silently truncates non-multiples; output updates may incur burst-latency and rely on the single-shot workaround.

## `sources/bpf-next/drivers/pinctrl/pinctrl-mlxbf3.c`
- Purpose: NVIDIA BlueField-3 pinctrl driver that switches pins between default hardware control and software-controlled GPIO mode through firmware-control set/clear registers.
- Important symbols/config: 56 pin descriptors, two FW-control register pairs split across pins 0-31 and 32-55, GPIO range mapping macros, dummy single-pin groups, and two mux functions (`hwfunc`, `gpiofunc`).
- Dependencies/integration: ACPI platform match `MLNXBF34`, four MMIO resources, `devm_pinctrl_register_and_init()` + `pinctrl_enable()`, then `pinctrl_add_gpio_ranges()` to bridge external GPIO numbering.
- Risks/study notes: `mlxbf3_get_group_pins()` returns `*pins = &selector`, which is a pointer to a stack value and looks invalid; `mlxbf3_pmx_get_groups()` returns a one-element group-name array but reports `MLXBF3_MAX_GPIO_PINS` groups, which is internally inconsistent and worth verifying first if this driver misbehaves.
