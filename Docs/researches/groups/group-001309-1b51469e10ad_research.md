## `sources/bpf-next/drivers/gpio/gpio-brcmstb.c`
Broadcom STB UPG GPIO driver with banked MMIO GPIO plus optional interrupt-controller support. Core state is `brcmstb_gpio_priv`/`brcmstb_gpio_bank`; probe parses `brcm,gpio-bank-widths`, builds one `gpio_generic_chip` per non-empty bank, creates a linear `irq_domain`, and wires a chained parent IRQ and PM callbacks for wake/quiesce/restore. Dependencies are gpiolib generic helpers, OF properties, irqdomain/chained IRQ APIs, and PM wake APIs; study the empty-bank numbering and width handling because real banks expose `ngpio=32` while `bank->width` may be smaller, so invalid offsets mostly degrade to warnings.

## `sources/bpf-next/drivers/gpio/gpio-bt8xx.c`
PCI GPIO driver that repurposes Brooktree BT8xx framegrabber GPIO pins as a 24-line `gpio_chip`. Important symbols are `bt8xxgpio`, `BT8XXGPIO_NR_GPIOS`, the `bgread/bgwrite` MMIO helpers, and suspend/resume state (`saved_outen`, `saved_data`); integration is via `pci_driver`, direct BAR0 mapping, and the external `bt848.h` register definitions. Risks/study notes: no IRQ support, GPIO numbering can be forced by the `gpiobase` module parameter, and the code assumes exclusive ownership of the BT8xx GPIO-related registers while disabling the device interrupts up front.

## `sources/bpf-next/drivers/gpio/gpio-by-pinctrl.c`
Minimal bridge that exposes a GPIO controller backed entirely by pinctrl consumer operations rather than dedicated GPIO registers. The chip delegates direction/value/config work to `pinctrl_gpio_*` and `gpiochip_generic_config`, matches `scmi-pinctrl-gpio`, and depends on internal `gpiolib.h` plus pinctrl consumer APIs. Study point: visible code never sets `ngpio`, so successful registration relies on lower-layer behavior not shown here; functionality is only as complete as the pinctrl provider’s `get_config`/`set_config` implementation.

## `sources/bpf-next/drivers/gpio/gpio-cadence.c`
Cadence 32-bit GPIO MMIO driver with optional irqchip and an AX3000 quirk that skips Linux-side pin initialization. `cdns_gpio_chip` wraps a `gpio_generic_chip`, keeps original bypass state, and programs IRQ type/mask via controller-specific registers; probe also honors `ngpios` and enables a peripheral clock. Integration is platform/DT (`cdns,gpio-r1p02`, `axiado,ax3000-gpio`), generic gpiolib helpers, and `gpio_irq_chip`; risk areas are the `skip_init` path preserving boot firmware state and the hard limit of 32 GPIOs/one parent IRQ.

## `sources/bpf-next/drivers/gpio/gpio-cgbc.c`
GPIO frontend for the Congatec Board Controller MFD, exposing 14 GPIOs through serialized controller commands rather than MMIO. Important pieces are `cgbc_gpio_cmd()`, split-bank command selection with `(offset > 7)`, and the mutex-protected read-modify-write helpers for value and direction. Integration depends on the parent `cgbc_device_data` and `cgbc_command()` transport; study note is that every get/set/direction operation is a transactional firmware round trip, so latency and failure handling matter more than with ordinary register GPIOs.

## `sources/bpf-next/drivers/gpio/gpio-clps711x.c`
Very small CLPS711X GPIO platform driver that instantiates a `gpio_generic_chip` from two MMIO resources (`data`, `dir`). Behavior is selected by the OF alias id: port D inverts direction semantics and port E exposes only 3 lines; match is `cirrus,ep7209-gpio`. Risks/study: the probe hard-depends on alias numbering `gpio0`..`gpio4`, so DT alias layout is part of the ABI, and there is no IRQ handling here.

## `sources/bpf-next/drivers/gpio/gpio-creg-snps.c`
Synopsys CREG GPIO driver for controllers where multiple GPIO outputs are packed into a single shared 32-bit control register with per-line bit widths/shifts. `creg_layout` encodes the hardware ABI (`shift`, `on`, `off`, `bit_per_gpio`), `creg_gpio_set()` does locked read-modify-write packing, and probe validates the chosen layout against `ngpios` before registering an output-only chip. Integration is via DT compatibles mapping to static layouts (`snps,creg-gpio-axs10x`, `snps,creg-gpio-hsdk`); risks are rigid layout dependence and lack of input/direction-in semantics.

## `sources/bpf-next/drivers/gpio/gpio-cros-ec.c`
ChromeOS EC GPIO driver that proxies GPIO get/set/info requests over the EC command protocol instead of local registers. Probe asks the EC for `ngpio` and all line names, prefixes them with `EC:`, and registers a sleeping `gpio_chip` whose value/direction queries use `EC_CMD_GPIO_GET` and whose writes use `EC_CMD_GPIO_SET`. Integration depends on `cros_ec_cmd()`, parent protocol device wiring, and EC protocol version 1 subcommands; study note is that there is no local direction control and writes are only valid when the system/EC policy allows them.

## `sources/bpf-next/drivers/gpio/gpio-crystalcove.c`
Intel Crystal Cove PMIC GPIO driver with 95 exposed lines, but only 16 physical GPIOs and one special virtual panel-control GPIO get real register translations. `to_reg()` is the key hardware map, GPIO ops use `regmap`, and IRQ support is implemented with a threaded parent IRQ plus deferred bus-locked register updates (`UPDATE_IRQ_TYPE`, `UPDATE_IRQ_MASK`). Risks/study: unsupported virtual GPIOs mostly no-op by returning 0, interrupt support only applies to the first 16 hardware GPIOs, and both GPIO/IRQ behavior is tightly coupled to PMIC register layout from the parent MFD.

## `sources/bpf-next/drivers/gpio/gpio-cs5535.c`
AMD CS5535/CS5536 GPIO driver plus exported helper API for other kernel users (`cs5535_gpio_set/clear/isset/set_irq/setup_event`). The generic `gpio_chip` side masks unavailable pins with the module parameter `mask`, manages low/high bank errata writes, and operates on I/O-port resources rather than MMIO. Major visible risk: the exported helpers use the file-scope singleton `cs5535_gpio_chip`, while probe allocates and registers a separate `priv` instance, so the code shown has a split-state hazard that is important to verify in surrounding tree context.

## `sources/bpf-next/drivers/gpio/gpio-da9052.c`
Dialog DA9052 PMIC GPIO driver using per-pin nibble fields in DA9052 register space. The template `reference_gp` defines 16 sleeping GPIOs with `get`, `set`, direction, and `to_irq`; implementation depends on `da9052_reg_read/update`, status registers C/D, and `regmap_irq_get_virq()` for IRQ mapping. Study notes: direction/value encoding is highly register-format-specific, there is no explicit `get_direction`, and optional platform data can still force a legacy GPIO base.

## `sources/bpf-next/drivers/gpio/gpio-da9055.c`
DA9055 PMIC GPIO driver, structurally similar to DA9052 but for only 3 lines and a different register layout (`DA9055_REG_GPIO0_1`, `DA9055_REG_GPIO_MODE0_2`). It uses a `reference_gp` template, sleeping operations via `da9055_reg_read/update`, and maps GPIO IRQs through the PMIC regmap IRQ domain. Risks/study: probe still honors legacy platform `gpio_base`, direction is inferred from packed port config bits, and there is no modern descriptor-only policy enforcement in the visible code.

## `sources/bpf-next/drivers/gpio/gpio-davinci.c`
Large TI DaVinci/Keystone GPIO controller with banked MMIO GPIO, two different IRQ topologies (unbanked direct IRQs vs banked demux), and suspend/resume context save. Core state sits in `davinci_gpio_controller`; probe reads `ti,ngpio` and `ti,davinci-gpio-unbanked`, maps up to five 32-bit register banks, and installs either a legacy irqdomain or direct parent IRQ programming. Study notes: this file is integration-heavy around clocks, irqchip selection, and PM; visible risks include complex parent-IRQ mutation paths and `davinci_gpio_save_context()` only clearing `intstat` for the last iterated bank.

## `sources/bpf-next/drivers/gpio/gpio-dln2.c`
GPIO/IRQ driver for the Diolan DLN-2 USB adapter, implemented as command/response transactions over the DLN2 MFD transport. `dln2_gpio` caches output direction in `output_enabled`, exposes debounce through `PIN_CONFIG_INPUT_DEBOUNCE`, and implements IRQ delivery by translating asynchronous `DLN2_GPIO_CONDITION_MET_EV` events into `generic_handle_domain_irq()`. Integration depends on `dln2_transfer*()` APIs and platform event callbacks; risk/study areas are transport latency, software-cached direction/IRQ state, and hardware IRQ enable state only being synchronized on irq bus unlock.

## `sources/bpf-next/drivers/gpio/gpio-ds4520.c`
Very small I2C/regmap-backed GPIO driver for the Analog Devices DS4520 I/O expander using the generic `gpio-regmap` layer. Probe reads a `reg` property as a per-instance register-page base, creates an 8-bit regmap, and points `gpio_regmap_config` at status, pullup, and control registers. Study note: all semantics are delegated to `gpio-regmap`, so the interesting ABI is the chosen register mapping; if the `reg` property is wrong, the driver will target the wrong page with no extra validation.

## `sources/bpf-next/drivers/gpio/gpio-dwapb.c`
Synopsys DesignWare APB GPIO driver with multi-port support, optional ACPI/DT IRQ routing, debounce on port A, shared reset/clock management, and suspend context preservation. `dwapb_gpio` owns an array of `dwapb_gpio_port`, each wrapping a `gpio_generic_chip`; child fwnodes describe `reg`, `ngpios`, optional per-line IRQs, and port A alone gets irqchip wiring and debounce `set_config`. Risks/study: only port A has interrupt/debounce support, ACPI uses a shared top-level IRQ request while OF uses chained parent handlers, and both-edge interrupts are emulated by polarity toggling based on sampled input state.

## `sources/bpf-next/drivers/gpio/gpio-eic-sprd.c`
Spreadtrum external interrupt controller driver exposing input-only GPIO-like lines for four hardware subtypes: debounce, latch, async, and sync EIC. `sprd_eic` combines a `gpio_chip` with subtype-specific register programming and a `gpio_irq_chip`; debounce/latch types emulate edge detection by flipping level polarity, while async/sync use explicit edge/level registers. Integration is unusual because all submodules share one global atomic notifier chain and one chained parent IRQ fan-out, so study concurrency/global-instance behavior and the subtype-specific trigger limitations carefully.

## `sources/bpf-next/drivers/gpio/gpio-elkhartlake.c`
Thin auxiliary-bus wrapper that instantiates Intel EHL PSE GPIO through the shared Tangier GPIO implementation. Probe obtains `ehl_pse_io_data` platform data, maps the resource, sets controller-specific wake register offsets and `ngpio=30`, then calls `devm_tng_gpio_probe()`. Main dependency and study point is external `gpio-tangier.h`/`GPIO_TANGIER` namespace behavior; this file itself mostly supplies bus glue and SoC constants.

## `sources/bpf-next/drivers/gpio/gpio-em.c`
Renesas Emma Mobile GIO driver with split MMIO regions, direct GPIO operations, a simple irqdomain, and per-line sense configuration in `GIO_IDT*` registers. `em_gio_priv` owns both base pointers and an `irq_chip`; GPIO free returns pins to input mode, and two parent IRQs share one handler that drains `GIO_MST` and dispatches `generic_handle_domain_irq()`. Risks/study: hardware trigger programming is quite custom, the irqdomain maps every child IRQ with `handle_level_irq`, and correct behavior depends on pinctrl request/free cooperation.

## `sources/bpf-next/drivers/gpio/gpio-en7523.c`
Airoha EN7523 GPIO controller using `gpio_generic_chip` for data access plus custom direction/output-enable handling across two 16-pin direction registers. `airoha_dir_set()` programs a 2-bit-per-pin direction layout and a separate output-enable bitmap; probe maps four resources (`data`, two `dir`, `output`) and registers a 32-line chip. Study notes: the controller model is unusual because output direction and output enable are separate, and there is no IRQ support or DT-configured line count in the visible code.

## `sources/bpf-next/drivers/gpio/gpio-ep93xx.c`
EP93xx GPIO driver built on `gpio_generic_chip`, with optional per-port interrupt support and software-shadowed interrupt configuration (`int_unmasked`, `int_enabled`, `int_type1/2`, `int_debounce`). It supports two IRQ topologies: shared A/B handlers using a request_irq path and F-port chained parent IRQs; both-edge is emulated by toggling polarity on ack, and debounce is exposed through `set_config`. Visible risk: if `ep93xx_setup_irqs()` fails, probe only logs via `dev_err_probe()` and still proceeds to register the GPIO chip, so GPIO and IRQ availability can diverge.

## `sources/bpf-next/drivers/gpio/gpio-exar.c`
GPIO child driver for Exar XR17V35X UART PCI chips, using the parent UART BAR mapping and a regmap to access MPIO select/level registers. `exar_gpio_chip` computes register/bit locations from `first_pin`, supports cascaded secondary devices by doubling `ngpio` and adding `cascaded_offset`, and registers a simple get/set/direction `gpio_chip`. Integration depends on the parent PCI UART driver having already mapped BAR0 and instantiated this platform device; no IRQ support is present here.

## `sources/bpf-next/drivers/gpio/gpio-f7188x.c`
Legacy Super-I/O GPIO driver for multiple Fintek/Nuvoton chips, discovered by probing config ports `0x2e`/`0x4e` at init time and creating one platform device plus one `gpio_chip` per static bank table. The key ABI is the Super-I/O register scheme (`superio_enter/select/inb/outb`), chip-specific bank layouts from `F7188X_GPIO_BANK`, and optional open-drain/push-pull control via `set_config`. Risks/study: it is global/singleton by design, uses direct config-port accesses on every GPIO op, and correctness depends on the hard-coded bank maps for each detected device id.

## `sources/bpf-next/drivers/gpio/gpio-ftgpio010.c`
Faraday FTGPIO010/Gemini/MOXA RT GPIO driver with `gpio_generic_chip`, chained interrupt handling, and optional debounce based on a shared prescaler clock. IRQ programming uses `GPIO_INT_TYPE`, `GPIO_INT_LEVEL`, and `GPIO_INT_BOTH_EDGE`; probe also clears all pending/enabled interrupts and disables debounce state before registering the chip. Important study note: the debounce prescaler is controller-global, so one line can lock in a single debounce period and later conflicting requests return `-ENOTSUPP`.

## `sources/bpf-next/drivers/gpio/gpio-fxl6408.c`
Fairchild FXL6408 I2C GPIO expander driver built entirely on `gpio-regmap` plus a device-id sanity check. The regmap access tables encode the visible register ABI, probe verifies the manufacturer bits in `DEVICE_ID`, forces `OUTPUT_HIGH_Z` off so outputs actually drive, and PM resume just re-syncs the cached regmap state. Dependencies are standard I2C/regmap/gpio-regmap layers; risk/study is mostly around the register-access policy and the fact that High-Z behavior is globally normalized at probe.

## `sources/bpf-next/drivers/gpio/gpio-ge.c`
Very small big-endian GPIO driver for GE FPGA-based devices, implemented with `gpio_generic_chip` only. DT match data provides `ngpio`, registers are fixed (`IN`, `OUT`, `DIRECT`), and probe simply maps the resource, initializes the generic chip, names it from the fwnode, and registers it. There is no IRQ support or controller-specific locking in this file, so it is primarily a thin integration shim.

## `sources/bpf-next/drivers/gpio/gpio-gpio-mm.c`
ISA driver for Diamond Systems GPIO-MM/GPIO-MM-12 boards using the shared i8255 regmap helper and module-supplied base I/O addresses. Probe reserves an 8-byte I/O range, maps it, creates a regmap with two PPI blocks, and registers 48 named GPIOs through `devm_i8255_regmap_register()`. Integration is entirely ISA/module-parameter based; the main operational risk is manual address provisioning and the lack of dynamic discovery or IRQ handling.

## `sources/bpf-next/drivers/gpio/gpio-graniterapids.c`
Intel Granite Rapids-D vGPIO platform driver exposing 128 ACPI-described pins from pad configuration space plus a shared status/enable interrupt block. `gnr_gpio` enforces host ownership on request, blocks writes to read-only locked pads via `ro_bitmap`, saves unlocked pad config across suspend, and supports only rising-edge or level-high child IRQ types because the controller cannot do falling/low/both in the visible API. Study notes: GPIO direction/value semantics are directly derived from pad DW bits, and IRQ usability additionally depends on a non-zero `INTSEL` field already programmed in hardware.

## `sources/bpf-next/drivers/gpio/gpio-grgpio.c`
Aeroflex Gaisler GRGPIO driver using `gpio_generic_chip`, big-endian MMIO, and a custom irqdomain that maps GPIO lines onto one or more underlying core IRQs defined by DT `irqmap`. `grgpio_priv` maintains software `imask` plus two IRQ metadata arrays: `uirqs[]` for real parent IRQs and `lirqs[]` for line-to-parent mapping; parent IRQs are requested lazily when the first mapping is created. Risk/study: the visible IRQ handler dispatches based on software mapping and mask without reading a per-line pending register, so understanding the underlying core’s IRQ behavior is essential.

## `sources/bpf-next/drivers/gpio/gpio-gw-pld.c`
Simple 8-bit I2C GPIO expander driver for Gateworks PLD hardware with open-drain semantics. Input mode is achieved by writing `1` to a bit in the single output shadow byte `out`, `get` reads the single input byte, and probe sets `I2C_M_IGNORE_NAK` because the hardware does not reliably ACK. Risks/study: there is no explicit direction query, all outputs default High-Z/input (`0xFF`), and read failures are collapsed to `0` in `gw_pld_get8()`, which can hide transport errors.
