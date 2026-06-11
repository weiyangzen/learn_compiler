## `sources/bpf-next/drivers/pinctrl/pinconf-generic.c`
Purpose: generic pinconf core for two areas guarded by config options: debugfs pretty-printing of generic/custom pin configuration, and firmware/DT parsing of generic pinconf and packed `pinmux` properties.

Important symbols/configuration:
- `conf_items[]` under `CONFIG_DEBUG_FS` maps `PIN_CONFIG_*` enums to display strings/units for dumps.
- `dt_params[]` under `CONFIG_OF` maps firmware property names like `"bias-pull-up"` or `"drive-strength"` to generic `PIN_CONFIG_*` values and default arguments.
- `parse_fw_cfg()` is the central parser: reads fwnode properties, packs them with `pinconf_to_config_packed()`, and performs conflict checks for mutually exclusive bias/drive settings.
- Exported helpers: `pinconf_generic_parse_dt_pinmux()`, `pinconf_generic_parse_dt_config()`, `pinconf_generic_dt_subnode_to_map()`, `pinconf_generic_dt_node_to_map()`, `pinconf_generic_dt_free_map()`.

Dependencies/integration:
- Sits between firmware descriptions and pinctrl drivers that expose `struct pinctrl_desc` plus optional `custom_params` / `custom_conf_items`.
- Uses core pinconf accessors from `pinconf.c` (`pin_config_get_for_pin()`, `pin_config_group_get()`), OF/fwnode property APIs, and `pinctrl-utils` map builders.
- Drivers with `.confops->is_generic = true` rely on this for DT parsing and for debugfs dumps without custom decode code.

Risks:
- `bitmap_zalloc(count, GFP_KERNEL)` result is not checked before bit operations.
- Conflict tracking assumes generic params fit within a bitmap indexed by `par->param`; the `par->param <= count` check is a tight coupling between enum values and table size.
- Conflict detections for drive strength / bias / drive mode only log errors; most cases do not fail parsing, so contradictory DT may still produce configs.
- `pinconf_generic_parse_dt_pinmux()` hardcodes an 8-bit mux + upper-bit pin ID packing scheme from `"pinmux"`.

Study notes:
- This file is the reusable DT/debugfs layer many pinctrl drivers hook via helper `dt_node_to_map` callbacks.
- The debug path appends driver-specific custom config items after the generic table, so custom decode stays pluggable.

## `sources/bpf-next/drivers/pinctrl/pinconf.c`
Purpose: core runtime glue for applying, validating, fetching, and debug-printing pin configuration settings in the pinctrl subsystem.

Important symbols/configuration:
- `pinconf_check_ops()` enforces that a driver implements either `.pin_config_set` or `.pin_config_group_set`.
- `pinconf_validate_map()` validates `PIN_MAP_TYPE_CONFIGS_*` map entries before registration.
- `pinconf_map_to_setting()` converts string-based map data into resolved pin/group selectors stored in `struct pinctrl_setting`.
- `pinconf_apply_setting()` dispatches settings to either `.pin_config_set` or `.pin_config_group_set`.
- `pinconf_set_config()` is the direct single-pin helper.
- Under `CONFIG_DEBUG_FS`, `pinconf_show_map()`, `pinconf_show_setting()`, and per-device debugfs initialization expose current config state.

Dependencies/integration:
- Consumes driver-provided `struct pinconf_ops` from `pctldev->desc->confops`.
- Uses core helpers like `get_pinctrl_dev_from_devname()`, `pin_get_from_name()`, and `pinctrl_get_group_selector()`.
- The generic debug path calls back into `pinconf_generic_dump_pins()` if the driver marked itself generic.

Risks:
- `pinconf_apply_setting()` aborts on first driver error; there is no rollback for multi-stage state transitions higher up.
- `pinconf_group_get()` locks `pctldev->mutex`, but single-pin `pin_config_get_for_pin()` leaves locking to caller/driver.
- `pinconf_free_setting()` is intentionally empty, so ownership of config arrays stays elsewhere; misuse would be easy if future callers assume deep ownership.

Study notes:
- This file is the bridge between board/machine pinctrl maps and live driver callbacks.
- Debugfs output is only as meaningful as the driver’s optional `pin_config_config_dbg_show()` / `pin_config_dbg_show()` implementations.

## `sources/bpf-next/drivers/pinctrl/pinconf.h`
Purpose: internal header defining the pinconf core/generic helper surface plus config-dependent stubs used by other pinctrl drivers.

Important symbols/configuration:
- `CONFIG_PINCONF` gates the core runtime APIs: `pinconf_check_ops()`, `pinconf_validate_map()`, `pinconf_map_to_setting()`, `pinconf_apply_setting()`, `pinconf_set_config()`, and get helpers.
- `CONFIG_PINCONF && CONFIG_DEBUG_FS` gates debug hooks `pinconf_show_map()`, `pinconf_show_setting()`, `pinconf_init_device_debugfs()`.
- `CONFIG_GENERIC_PINCONF && CONFIG_DEBUG_FS` gates generic dump helpers.
- `CONFIG_GENERIC_PINCONF && CONFIG_OF` gates DT config/pinmux parsing helpers.
- `CONFIG_GENERIC_PINCTRL && CONFIG_OF` declares `pinctrl_generic_pins_function_dt_node_to_map()`.

Dependencies/integration:
- Included by drivers and core code to avoid ifdef sprawl; unsupported features collapse to inline stubs returning `0` or `-ENOTSUPP`.
- Exposes only internal pinctrl-facing APIs, not a user-facing UAPI.

Risks:
- Stub behavior varies: some APIs silently succeed with no effect, others return `-ENOTSUPP`; callers must know which contract they are depending on.
- `pin_config_group_get()` only exists in the enabled branch; there is no stub in the disabled branch because users are expected not to call it without `CONFIG_PINCONF`.

Study notes:
- This header defines the compile-time feature matrix for the pinconf subsystem.
- Reading the stubs is useful to understand which codepaths are expected to degrade gracefully versus hard-fail when config options are off.

## `sources/bpf-next/drivers/pinctrl/pinctrl-amd.c`
Purpose: combined AMD GPIO, pinctrl, pinmux, pinconf, IRQ, suspend, and ACPI wake driver for a memory-mapped GPIO block with optional IOMUX support.

Important symbols/configuration:
- GPIO ops: `amd_gpio_get_direction()`, `amd_gpio_direction_input/output()`, `amd_gpio_get_value()`, `amd_gpio_set_value()`.
- Pinconf: `amd_pinconf_get/set()`, group wrappers, and `amd_gpio_set_config()`; supported params are debounce, pull-up, pull-down, and drive strength.
- IRQ stack: `amd_gpio_irqchip`, `amd_gpio_irq_enable/disable/mask/unmask/set_type/set_wake/eoi()`, `do_amd_gpio_irq_handler()`.
- Pinmux/pinctrl: `amd_pinctrl_ops`, `amd_pmxops`, `amd_set_mux()`, `amd_get_iomux_res()`.
- Power management: suspend/hibernate save/restore plus ACPI s2idle helpers under `CONFIG_PM_SLEEP`, `CONFIG_SUSPEND`, `CONFIG_ACPI`.

Dependencies/integration:
- Registers both a `pinctrl_dev` and a `gpio_chip`; links them via `gpiochip_add_pin_range()`.
- Uses generic DT mapping helper `pinconf_generic_dt_node_to_map_group` when `CONFIG_OF` is enabled.
- Depends heavily on register field definitions and static topology tables from `pinctrl-amd.h`.
- Integrates with ACPI wakeup plumbing via `acpi_register_wakeup_handler()` and optional LPS0 callbacks.

Risks:
- `amd_pinconf_set()` holds `gpio_dev->lock` and on debounce config calls `amd_gpio_set_debounce()`, which does register I/O without taking that lock; safe only because caller already holds it, but the layering is subtle.
- `amd_gpio_irq_set_type()` busy-waits in a tight loop while holding a raw spinlock until `INTERRUPT_ENABLE` reads back set; that is a deliberate hardware workaround but has latency/lockup risk if hardware misbehaves.
- `amd_gpio_irq_set_wake()` logs failures from `enable_irq_wake()` / `disable_irq_wake()` but always returns `0`, hiding wake setup failure from callers.
- Group config get/set treats the first pin as representative for reads and returns `-ENOTSUPP` on any per-pin failure during writes, without partial progress reporting.

Study notes:
- The driver is architected around one 32-bit register per GPIO pin (`base + pin * 4`) plus a few global wake-status registers.
- Optional IOMUX exposure is runtime-detected from a `"pinctrl-resource-names"` resource named `"iomux"`; without it, the driver becomes GPIO/pinconf-only.

## `sources/bpf-next/drivers/pinctrl/pinctrl-amd.h`
Purpose: AMD driver-private hardware description header containing register fields, pin/group/function tables, and the central `struct amd_gpio`.

Important symbols/configuration:
- Register offsets and bit definitions such as `WAKE_INT_MASTER_REG`, `INTERRUPT_*`, `PULL_*`, `OUTPUT_*`, `DRV_STRENGTH_*`, debounce fields, and wake-source masks.
- `struct amd_function` describes one IOMUX selector with up to `NSELECTS` groups.
- `struct amd_gpio` is the runtime state shared across GPIO, pinctrl, IRQ, and PM paths.
- Large static topology tables:
- `kerncz_pins[]` lists exported pins.
- `kerncz_groups[]` enumerates per-pin function groups plus fixed groups like `i2c0`, `uart0`.
- `pmx_functions[]` maps each muxable GPIO index to its four `"IMX_Fx_GPIOy"` groups.

Dependencies/integration:
- Included only by `pinctrl-amd.c`; the tables are the driver’s hardware ABI knowledge.
- Uses kernel pinctrl macros like `PINCTRL_PIN()` and `PINCTRL_PINGROUP()` to build descriptors.

Risks:
- The topology is fully static and verbose; mismatches between tables and hardware are hard to audit.
- `PINGROUP` uses `(int[]){ ... }` for `funcs` in other drivers, but here the AMD tables avoid function lists entirely; group/function consistency depends on the macros expanding exactly as intended.
- Pins are non-contiguous in places (for example no `GPIO_63` entry is visible), so consumers must rely on descriptor tables rather than numeric assumptions.

Study notes:
- This file is effectively the AMD pin database.
- The `"IMX_F0_GPIOx"`..`"IMX_F3_GPIOx"` naming convention is what `amd_set_mux()` matches against when programming the IOMUX byte registers.

## `sources/bpf-next/drivers/pinctrl/pinctrl-amdisp.c`
Purpose: minimal AMD display/ISP pinctrl+GPIO driver exposing three output-only GPIO-style control pins.

Important symbols/configuration:
- `amdisp_pinctrl_data` bundles static tables from `pinctrl-amdisp.h`.
- `struct amdisp_pinctrl` carries the pinctrl descriptor, gpiochip, gpio range, MMIO base, and a raw spinlock.
- Pinctrl ops only expose group enumeration (`amdisp_get_groups_count/name/pins`); there is no pinmux op implementation.
- GPIO ops are output-centric: `amdisp_gpio_get_direction()` always returns output, input direction is unsupported, output direction is a no-op, and reads/writes toggle `BIT(GPIO_CONTROL_PIN)` at three fixed offsets.

Dependencies/integration:
- Uses `devm_pinctrl_register_and_init()` + `pinctrl_enable()` to publish the pin controller, then `devm_gpiochip_add_data()` and `pinctrl_add_gpio_range()` to link GPIO numbering back to pins.
- Depends on static pin/group/range tables from `pinctrl-amdisp.h`.

Risks:
- `pdev->dev.init_name = DRV_NAME` mutates the device name during probe, which is unusual and can affect label strings and bindings unexpectedly.
- Only three hardcoded offsets exist; `gpio_offset[gpio]` assumes `gpio < 3`.
- No pinmux/conf support is wired despite header definitions for functions/groups, so this is much closer to a fixed-function GPIO façade than a full mux driver.

Study notes:
- The hardware model appears to be “GPIO-like output bit at sparse MMIO offsets,” not a general-purpose pin controller.
- The gpio range names (`gpio0`..`gpio2`) are the main user-visible identifiers.

## `sources/bpf-next/drivers/pinctrl/pinctrl-amdisp.h`
Purpose: static pin/group/function metadata for the AMDISP driver.

Important symbols/configuration:
- `amdisp_pins[]`: three pins named `GPIO_0`..`GPIO_2`.
- `amdisp_range_pins[]` and `amdisp_range_pins_name[]`: GPIO-visible range numbering/names.
- `enum amdisp_functions` and `amdisp_functions[]`: only one exported function, `gpio`.
- `struct amdisp_function` and `struct amdisp_pingroup`: local metadata types.
- `amdisp_groups[]`: three one-pin groups, each with `offset = id`.

Dependencies/integration:
- Consumed directly by `pinctrl-amdisp.c` to populate the runtime `amdisp_pinctrl_data`.
- Uses local macros `AMDISP_GPIO_PINS`, `FUNCTION`, and `PINGROUP` to keep the tables compact.

Risks:
- `struct amdisp_pingroup.funcs` is declared `unsigned int *` but `PINGROUP` initializes it with `(int[]){ ... }`; the types are compatible enough for C compilation but not especially clean.
- The header models pinmux concepts that the `.c` file currently does not expose through `pmxops`.

Study notes:
- The header is intentionally tiny; it describes a fixed three-pin block with one logical function.
- Group names `gpio0`..`gpio2` are what the gpiochip range and pinctrl groups line up on.

## `sources/bpf-next/drivers/pinctrl/pinctrl-apple-gpio.c`
Purpose: Apple SoC unified pinctrl, GPIO, and external IRQ driver built around one register per pin plus grouped interrupt status registers.

Important symbols/configuration:
- Register model: `REG_GPIO(x)` for per-pin config, `REG_IRQ(g, x)` for grouped IRQ status/ack, with bitfields for mode, pull, input enable, drive strength, schmitt, IRQ group, and lock.
- Uses a `regmap` (`regmap_config`) for most register updates, but direct `readl_relaxed()` for live input reads and IRQ status.
- DT mapping is custom: `apple_gpio_dt_node_to_map()` parses a `pinmux` array of packed values using `APPLE_PIN()` / `APPLE_FUNC()` macros from the binding header.
- Pinmux is strict and simple: selector `0` is always GPIO, other selectors map to `"periph1"`..`"periph3"`.
- IRQ flow: startup assigns group 0 and input mode, mask/unmask rewrite the mode field, ack writes a bit to the appropriate `REG_IRQ()` register, chained parent handler fan-outs pending bits to the GPIO irqdomain.

Dependencies/integration:
- Depends on `dt-bindings/pinctrl/apple.h` for packed `pinmux` decoding macros.
- Uses generic pinctrl/pinmux helpers (`pinctrl_generic_add_group()`, `pinmux_generic_add_function()`), so groups are dynamically generated as one group per pin at probe time.
- Registers gpiochip parent IRQ handling only when the DT node also advertises `interrupt-controller`.

Risks:
- `apple_gpio_irq_startup()` hardcodes `REG_GPIOx_GRP` to 0 for every line, while parent-handler dispatch uses per-parent group indices; multi-parent/group semantics deserve scrutiny.
- `apple_gpio_register()` allocates `girq->parents`/`irq_data`, passes them into gpiochip setup, then immediately frees them before returning; if the gpiochip core does not deep-copy those arrays, this is a lifetime bug.
- `apple_gpio_get_reg()` returns `0` on regmap read failure, potentially masquerading as a valid configuration.
- No visible pinconf ops: pull/drive/schmitt fields exist but are only manipulated indirectly through mode/mux paths.

Study notes:
- The driver dynamically sizes itself from DT property `apple,npins`; it is a generic Apple pinctrl block rather than SoC-specific pin tables.
- The design treats each physical pin as both a pinctrl group and a GPIO line, minimizing static metadata.

## `sources/bpf-next/drivers/pinctrl/pinctrl-artpec6.c`
Purpose: Axis ARTPEC-6 pinctrl/pinmux/pinconf driver with static pin tables, group/function tables, and direct MMIO programming for mux, bias, and drive strength.

Important symbols/configuration:
- Hardware constants define mux select, pull/bias (`UDC0/UDC1`), and drive strength fields.
- `artpec6_pin_groups[]` assigns each named peripheral group a fixed pin list and one of four mux configs (`ARTPEC6_CONFIG_0..3`).
- `artpec6_pmx_reg_offset()` handles a non-linear register map with holes.
- Pinmux ops: enumerate static functions/groups, `artpec6_pmx_set()` selects the per-group mux value, `artpec6_pmx_request_gpio()` forces config 0 for lower pins.
- Generic pinconf ops (`.is_generic = true`) support `PIN_CONFIG_BIAS_DISABLE`, `PIN_CONFIG_BIAS_PULL_UP`, `PIN_CONFIG_BIAS_PULL_DOWN`, and `PIN_CONFIG_DRIVE_STRENGTH`.

Dependencies/integration:
- Hooks DT parsing through `pinconf_generic_dt_node_to_map_all`, so mux + config maps are built by the shared generic parser.
- Uses `pinctrl_register()` / `pinctrl_unregister()` rather than devm registration.
- The whole topology is static in this one file: pins, groups, functions, and register mapping.

Risks:
- `uart4grps[]` references `"uart4grp1"`, but only `"uart4grp0"` is visible in `artpec6_pin_groups[]`; that mismatch would break function-group lookup.
- `artpec6_pconf_get()` prints `pmx->pins[pin].name` when `pin >= num_pins`, which would itself index out of bounds on the error path.
- `artpec6_pmx_reset()` iterates `i < ARTPEC6_LAST_PIN` where `ARTPEC6_LAST_PIN` is documented as “97 pins”; with zero-based numbering and 97 visible pins (`0..96`), the last valid pin is skipped.
- `uart3grp1` comment says “Only RX/TX” but uses full `ARRAY_SIZE(uart3_pins0)`.

Study notes:
- This driver is a good example of a classic static pinctrl implementation: no gpiochip, no dynamic tables, and a narrow generic pinconf surface.
- Group `.config` values are the critical link between human-readable function names and the hardware `SEL` field.

## `sources/bpf-next/drivers/pinctrl/pinctrl-as3722.c`
Purpose: ams AS3722 PMIC pinctrl + GPIO driver for eight multifunction GPIO pins, with software-tracked pinconf state and I2C/SPI register updates via the parent MFD.

Important symbols/configuration:
- Static pin/group/function model: each pin is its own group (`as3722_pingroups[]`), and each function in `as3722_pin_function[]` is available on all groups with a specific `mux_option`.
- `struct as3722_pctrl_info` is the central runtime object, including cached `gpio_control[]` state (`mode_prop`, `io_function`).
- Pinmux ops program `AS3722_GPIOn_CONTROL_REG()` via `as3722_update_bits()` and may force output mode for some special-output functions.
- Pinconf ops support pull-up, pull-down, high-impedance, open-drain, and bias-disable by mutating cached `mode_prop`; actual direction-dependent register mode is chosen later by `as3722_pinctrl_gpio_set_direction()`.
- GPIO ops use parent-chip register accessors (`as3722_read()`, `as3722_update_bits()`), and GPIO-to-IRQ maps lines through `as3722_irq_get_virq()`.

Dependencies/integration:
- Relies on the AS3722 MFD parent (`struct as3722`) and its register helper APIs/macros from `<linux/mfd/as3722.h>`.
- Uses generic DT map helper `pinconf_generic_dt_node_to_map_pin`.
- Registers both pinctrl and gpiochip from a platform child device, inheriting firmware node from the parent with `device_set_node()`.

Risks:
- Pinconf state is largely cached in `gpio_control[]`; if boot firmware or another kernel path changes hardware state directly, the cache may drift.
- `PIN_CONFIG_BIAS_PULL_PIN_DEFAULT` is accepted in `set` but ignored.
- `as3722_pinctrl_gpio_request_enable()` only rejects non-GPIO use when `io_function` is nonzero, so function selector `0` is treated as free even if other mode bits are active.
- No explicit synchronization is visible around `gpio_control[]` cache updates.

Study notes:
- The driver separates “logical pin properties” from “actual direction/mode register encoding,” which is why pinconf only edits `mode_prop`.
- Because this is a PMIC GPIO block, `.can_sleep = true` is set on the gpiochip.

## `sources/bpf-next/drivers/pinctrl/pinctrl-at91-pio4.c`
Purpose: integrated Atmel/Microchip PIO4 pinctrl + gpio + irq controller driver with custom pinconf support and full DT-driven per-pin mux/config parsing.

Important symbols/configuration:
- Hardware register model centers on banked `MSKR/CFGR/PDSR/...` registers; a write to `MSKR` selects which line subsequent `CFGR` accesses target.
- Custom pinconf parameter `ATMEL_PIN_CONFIG_DRIVE_STRENGTH` extends generic pinconf via `atmel_custom_bindings[]` and `pinctrl_desc.custom_params`.
- DT parsing is custom: `atmel_pctl_dt_subnode_to_map()` reads `pinmux` u32 entries using `ATMEL_GET_PIN_NO/FUNC/IOSET` and combines them with generic pinconf parsing from `pinconf_generic_parse_dt_config()`.
- GPIO support includes banked interrupts, multiple get/set helpers, and wake-source bookkeeping.
- Pinconf group/pin ops expose pull-up/down/disable, open-drain vs push-pull, schmitt, debounce, level output, optional slew rate, and the custom drive-strength field.

Dependencies/integration:
- Registers a single pinctrl device and gpiochip covering all banks described by compatible-specific `atmel_pioctrl_data`.
- Uses generic gpio `set_config = gpiochip_generic_config`, so GPIO consumers can flow into pinconf.
- Compatible data controls bank count, last-bank pin count, and whether slew rate is supported.

Risks:
- `atmel_conf_pin_config_set()` interprets `PIN_CONFIG_INPUT_SCHMITT_ENABLE` unusually: `arg == 0` sets the schmitt bit, nonzero clears it.
- `atmel_conf_pin_config_set()` silently ignores unsupported slew-rate requests when the SoC lacks support.
- `atmel_conf_pin_config_set()` writes output level immediately for `PIN_CONFIG_LEVEL`, so configuration ordering matters if clients expect pure metadata changes.
- `atmel_pctl_dt_subnode_to_map()` attaches group config maps for every pin in a node; shared config arrays are reused across generated maps, so lifetime relies on pinctrl map ownership conventions.

Study notes:
- This driver models “one pin equals one group,” unlike older AT91-style grouped-function drivers.
- The `MSKR` + `CFGR` access pattern is the key hardware quirk to remember; every per-pin read/write goes through that selector.

## `sources/bpf-next/drivers/pinctrl/pinctrl-at91.c`
Purpose: older AT91 pinctrl/GPIO stack split across GPIO-bank platform devices plus a top-level pinctrl device that parses `atmel,pins` DT data into groups/functions and config bitfields.

Important symbols/configuration:
- Core data structures:
- `struct at91_gpio_chip` for each GPIO bank, including IRQ chaining and clocking.
- `struct at91_pinctrl` for global mux/function/group metadata.
- `struct at91_pmx_pin` encodes bank/pin/mux/config for one pin entry from DT.
- Internal config bitfield format (`PULL_UP`, `MULTI_DRIVE`, `DEGLITCH`, `PULL_DOWN`, `DIS_SCHMIT`, drive-strength bits, output bits, debounce bits, slew-rate bits) is stored directly in `grp->pins_conf[i].conf`.
- Multiple `at91_pinctrl_mux_ops` variants abstract SoC differences: rm9200, sam9x5, sam9x60, sama5d3.
- DT flow:
- GPIO bank devices probe first and populate global `gpio_chips[]`.
- Top-level pinctrl probe defers until all active bank devices exist.
- `at91_pinctrl_parse_functions()` / `parse_groups()` build function/group tables from the device tree.

Dependencies/integration:
- Strongly tied to DT shape: top-level pinctrl node contains function nodes; group nodes carry `atmel,pins = <bank pin mux config ...>`.
- Uses two platform drivers registered together at init: `gpio-at91` and `pinctrl-at91`.
- GPIO banks expose irqdomains and chained handlers; top-level pinctrl later adds gpio ranges and pin ranges.

Risks:
- Global state (`gpio_chips[]`, `gpio_banks`) couples multiple platform instances and probe ordering.
- `at91_dt_node_to_map()` stores config pointers directly to `grp->pins_conf[i].conf`, so maps reference mutable driver-owned memory rather than copied arrays.
- `at91_pinconf_set()` treats each config word as an aggregate internal bitfield, not Linux generic `PIN_CONFIG_*` packing, so this driver does not use `pinconf-generic`.
- Probe deferral depends on counting active GPIO-bank child nodes correctly; mismatches between DT and probed banks will stall pinctrl registration.

Study notes:
- This file represents the older AT91 pinctrl architecture, with much more driver-private config encoding than newer generic-pinconf-based drivers.
- The mux-op abstraction layer is the main portability mechanism across AT91/SAMA5/SAM9 generations.
