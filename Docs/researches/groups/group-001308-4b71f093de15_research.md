## `sources/bpf-next/drivers/gpio/Makefile`
- Purpose: Kbuild manifest for `drivers/gpio`, wiring core gpiolib objects and a large sorted set of controller/expander drivers behind `CONFIG_*` switches; `ccflags-$(CONFIG_DEBUG_GPIO) += -DDEBUG` enables per-file debug code at build time.
- Important configuration: core pieces include `gpiolib.o`, `gpiolib-devres.o`, legacy/OF/cdev/sysfs/ACPI helpers, `gpiolib-swnode.o`, and `gpiolib-shared.o`; composite objects are declared for `gpiolib-acpi-y` and `gpio-generic-$(CONFIG_GPIO_GENERIC) += gpio-mmio.o`.
- Integration/risk/study notes: this file is the index for which drivers can exist in a build and which support code they require; ordering is mostly maintenance-oriented, but missing/incorrect `CONFIG_` wiring here would silently exclude a driver or helper from the kernel image.

## `sources/bpf-next/drivers/gpio/gpio-104-dio-48e.c`
- Purpose: ISA GPIO driver for ACCES 104-DIO-48E/24E boards, exposing 48 GPIOs via two i8255 PPIs and also registering an i8254 timer block; module parameters `base[]` and `irq[]` select ISA resources.
- Important symbols/config: custom regmap access tables model sparse port layout and special control ports (`DIO48E_ENABLE_INTERRUPT`, `...COUNTER_TIMER_ADDRESSING`, `...CLEAR_INTERRUPT`); `dio48e_regmap_irqs[]` only maps Port C bit 3 of each PPI as IRQ-capable; probe builds one regmap for GPIO/control space and one for the i8254 window, then registers regmap-IRQ, i8254, and i8255 helpers.
- Dependencies/integration/risk/study notes: depends on `gpio-i8255.h`, I8255/I8254 exported namespaces, ISA core, regmap IRQ, and ioport MMIO mapping; locking is explicit with raw spinlocks because GPIO and PIT share an address window; the unusual enable/disable-by-read/write semantics and precious registers are worth tracing if debugging interrupt masking or timer access races.

## `sources/bpf-next/drivers/gpio/gpio-104-idi-48.c`
- Purpose: ISA input-only GPIO driver for ACCES 104-IDI-48 variants, exporting 48 lines and a regmap-backed IRQ domain; resources again come from `base[]` and `irq[]` module parameters.
- Important symbols/config: `idi_48_reg_mask_xlate()` maps logical GPIO offsets into the board’s non-linear register layout; regmap is read-mostly with write-prohibited data range and `IDI48_IRQ_STATUS` marked precious; every GPIO gets a `regmap_irq`, but masks are shared per 8-bit register via `BIT((_id) / 8)`.
- Dependencies/integration/risk/study notes: integrates through `gpio_regmap` plus `devm_regmap_add_irq_chip`; IRQ support is `IRQ_TYPE_EDGE_BOTH` only in this file; study the offset translation carefully because logical numbering does not match physical register order.

## `sources/bpf-next/drivers/gpio/gpio-104-idio-16.c`
- Purpose: ISA driver for ACCES 104-IDIO-16 family, delegating most GPIO semantics to a shared `gpio-idio-16` helper while supplying board-specific regmap layout and IRQ mapping.
- Important symbols/config: regmap tables expose only a handful of ports (`0x0-0x5`) with register `0x2` marked precious; only GPIOs 16-31 are interrupt-capable, expressed by `IDIO_16_REGMAP_IRQ(_id)` placing 16 IRQ descriptors at logical offsets 16..31.
- Dependencies/integration/risk/study notes: probe is thin: reserve/ioport-map, create regmap, populate `struct idio_16_regmap_config`, and call `devm_idio_16_regmap_register`; because the visible file offloads behavior to `gpio-idio-16.h`, deeper semantics like line naming and IRQ status handling live outside this subset.

## `sources/bpf-next/drivers/gpio/gpio-74x164.c`
- Purpose: SPI GPIO expander driver for chained serial-in/parallel-out shift registers, exposing `8 * registers-number` output lines and optionally gating output enable through an `"enable"` GPIO descriptor.
- Important symbols/config: `struct gen_74x164_chip` stores shadow bytes in reverse bank order because SPI shift order is opposite logical numbering; GPIO ops read/write only the shadow buffer and push it with `spi_write()`, including `set_multiple()` for batched updates; probe requires the firmware property `"registers-number"`.
- Dependencies/integration/risk/study notes: depends on SPI, gpiod consumer API, and property API; the driver advertises IDs/compatibles for `74hc595`/`74lvc594` even though the file/banner say `74x164`, so naming/device matching is a point to double-check when studying board bindings.

## `sources/bpf-next/drivers/gpio/gpio-74xx-mmio.c`
- Purpose: tiny platform/MMIO driver that wraps simple 74xx logic chips as fixed-direction GPIO banks using the generic MMIO GPIO helper.
- Important symbols/config: `mmio_74xx_gpio_ids[]` encodes both direction (`MMIO_74XX_DIR_IN`/`OUT`) and bit count in the `of_match_table` `.data`; probe initializes `gpio_generic_chip`, then overrides direction callbacks so input-only or output-only behavior matches the matched compatible.
- Dependencies/integration/risk/study notes: integration is almost entirely through `gpio_generic_chip_init()` and OF match data; there is no IRQ or debounce support; the driver assumes a straightforward data register width derived from bit count and does not model any per-chip timing or tristate nuances.

## `sources/bpf-next/drivers/gpio/gpio-adnp.c`
- Purpose: I2C GPIO expander driver for Avionic Design N-bit parts, with optional nested IRQ controller support and software-emulated edge/level detection.
- Important symbols/config: register macros (`GPIO_DDR/PLR/IER/ISR/PTR`) depend on `reg_shift`, derived from `nr-gpios`; GPIO direction/value ops serialize SMBus access with `i2c_lock`; IRQ state is tracked in six per-register bitmaps (`irq_enable`, `irq_level`, `irq_rise`, `irq_fall`, `irq_high`, `irq_low`) and flushed in `adnp_irq_bus_unlock()`.
- Dependencies/integration/risk/study notes: depends on SMBus byte transactions, gpiolib irqchip helpers, and a threaded parent IRQ; `interrupt-controller` property toggles IRQ mode; `adnp_irq()` computes pending events partly from cached previous levels, but the visible code never updates `irq_level` after handling, which is a high-value point to verify when reading history or testing interrupt behavior.

## `sources/bpf-next/drivers/gpio/gpio-adp5520.c`
- Purpose: platform GPIO child for the ADP5520 PMIC MFD, exposing only GPIO-capable pins selected by platform data.
- Important symbols/config: `struct adp5520_gpio` keeps a LUT from logical GPIO index to hardware bit and a bitmap of lines currently treated as outputs; probe requires `struct adp5520_gpio_platform_data`, filters enabled pins via `gpio_en_mask`, and programs PMIC registers such as `ADP5520_GPIO_CFG_*`, `GPIO_OUT`, `GPIO_PULLUP`, and `LED_CONTROL`.
- Dependencies/integration/risk/study notes: tightly coupled to the ADP5520 MFD API (`adp5520_read/set_bits/clr_bits`) and legacy platform data rather than firmware properties; there is no IRQ support here; because output tracking is software-maintained, correctness depends on all direction changes flowing through this driver.

## `sources/bpf-next/drivers/gpio/gpio-adp5585.c`
- Purpose: GPIO subdriver for ADP5585/ADP5589 keypad/GPIO MFDs, supporting GPIO, pinconf-style bias/drive/debounce, pin usage arbitration, and GPIO IRQ delivery via parent key-event notifications.
- Important symbols/config: `struct adp5585_gpio_chip` abstracts register layout differences between 5585 and 5589, including bank/bit mapping and whether pull-config fields have a hole; GPIO request/free manipulate parent `pin_usage`; IRQ handling uses bitmaps `irq_mask`, `irq_en`, `irq_active_high` plus a notifier callback translating parent key events into nested GPIO IRQs.
- Dependencies/integration/risk/study notes: relies on parent `struct adp5585_dev`, regmap, platform ID `driver_data`, and blocking notifier chain registration; IRQ support is edge-only (`IRQ_TYPE_EDGE_BOTH` accepted, active-high state selects rising vs falling); study both the event-to-GPIO offset mapping and the pin reservation path because GPIO and keypad functions share pins.

## `sources/bpf-next/drivers/gpio/gpio-aggregator.c`
- Purpose: virtual GPIO forwarder/aggregator framework plus userspace control planes (configfs and legacy sysfs) for creating synthetic gpiochips that proxy operations to existing GPIO descriptors.
- Important symbols/config: `struct gpiochip_fwd` is the reusable forwarding engine with descriptor array, valid mask, optional delay timings, and exported helper API under namespace `GPIO_FORWARDER`; `struct gpio_aggregator`/`gpio_aggregator_line` implement configfs objects, lookup table construction, software-node line naming, and platform-device activation for driver `gpio-aggregator`.
- Dependencies/integration/risk/study notes: spans configfs, gpiod lookup tables, software nodes, platform devices, and GPIO array APIs; locking is careful because configfs callbacks, module refcounting, and device activation can deadlock if ordered badly; this is the largest file in the subset and the main study hotspots are activation/deactivation lifecycle, legacy sysfs parsing, and the exported forwarder API surface.

## `sources/bpf-next/drivers/gpio/gpio-altera-a10sr.c`
- Purpose: platform GPIO child for the Altera Arria10 MAX5 System Resource chip, exposing 12 PMIC-style GPIOs through a parent regmap.
- Important symbols/config: static template `altr_a10sr_gc` provides get/set/direction ops; valid input/output ranges are enforced relative to `ALTR_A10SR_LED_VALID_SHIFT`, with reads coming from `ALTR_A10SR_PBDSW_REG` and outputs written into `ALTR_A10SR_LED_REG`.
- Dependencies/integration/risk/study notes: depends on the parent `struct altr_a10sr` MFD for the regmap and on DT compatible `"altr,a10sr-gpio"`; the line numbering is offset by LED-valid shift constants, so register-to-GPIO mapping is not direct and is worth checking against parent header definitions.

## `sources/bpf-next/drivers/gpio/gpio-altera.c`
- Purpose: MMIO GPIO controller driver for Altera PIO IP, with optional single-parent IRQ support whose trigger type must match hardware-synthesized configuration.
- Important symbols/config: registers are simple (`DATA`, `DIR`, `IRQ_MASK`, `EDGE_CAP`); driver stores one `interrupt_trigger` from firmware property `altr,interrupt-type`, and `irq_set_type()` merely validates requested type against that fixed hardware mode; chained handlers differ for edge-capture vs level-high behavior.
- Dependencies/integration/risk/study notes: depends on platform resources and OF compatible `"altr,pio-1.0"`; locking is raw-spin based around register RMW paths; a visible quirk is function name `altera_gpio_irq_leveL_high_handler`, but behavior is still clear; this file is a good example of a GPIO IRQ domain that cannot retime triggers per-line.

## `sources/bpf-next/drivers/gpio/gpio-amd-fch.c`
- Purpose: platform GPIO driver for AMD G-series FCH GPIO MMIO block, using board-specific platform data to map logical GPIOs onto register indices.
- Important symbols/config: hard-coded resource covers `AMD_FCH_MMIO_BASE + AMD_FCH_GPIO_BANK0_BASE`; direction/read/write are single-bit flags within per-GPIO 32-bit registers (`DIRECTION`, `WRITE`, `READ`); `amd_fch_gpio_pdata` supplies `gpio_reg[]`, names, and line count.
- Dependencies/integration/risk/study notes: this is platform-data driven rather than firmware-discovered, and there is no IRQ support; locking is a plain spinlock around relaxed MMIO operations; correctness depends heavily on external platform data because register layout is indirect.

## `sources/bpf-next/drivers/gpio/gpio-amd8111.c`
- Purpose: legacy GPIO driver for AMD 8111 southbridge, discovered by scanning PCI devices but registered as a standalone gpiolib provider rather than a PCI driver.
- Important symbols/config: uses PM base config space to map an I/O port window, then exposes 32 GPIOs through byte registers `AMD_REG_GPIO(i)`; request/free save and restore per-pin original register state in `orig[]`; direction/set paths force software GPIO mode and preserve debounce bits.
- Dependencies/integration/risk/study notes: notable integration choice is manual `for_each_pci_dev()` discovery because the SMBus function is expected to own the PCI device; resource management is older-style (`gpiochip_add_data`, `ioport_map`, global static device state), so lifetime and multi-device assumptions are important study points.

## `sources/bpf-next/drivers/gpio/gpio-amdpt.c`
- Purpose: ACPI/platform driver for AMD Promontory GPIO, implemented as a thin wrapper around `gpio_generic_chip`.
- Important symbols/config: MMIO registers are direction/input/output plus sync/clockrate; `request`/`free` manage ownership bits in `PT_SYNC_REG`; ACPI IDs choose line count via match data (`PT_TOTAL_GPIO` or `PT_TOTAL_GPIO_EX`).
- Dependencies/integration/risk/study notes: requires an ACPI companion and platform MMIO resource, no DT path is present; initialization clears sync and clockrate registers after registration; there is no IRQ support in the visible file.

## `sources/bpf-next/drivers/gpio/gpio-arizona.c`
- Purpose: GPIO interface for Wolfson/Cirrus Arizona-class audio codecs, with PM-runtime-aware handling for persistent/input lines.
- Important symbols/config: template chip supports get/set and direction changes against `ARIZONA_GPIO1_CTRL + offset`; `gpiochip_line_is_persistent()` is used to decide whether changing direction should interact with autosuspend; `get()` may resume the device and drop regcache for physical reads of input pins.
- Dependencies/integration/risk/study notes: tightly coupled to `struct arizona`, its regmap, runtime PM, and variant IDs; probe chooses `ngpio` by codec type and optionally honors `pdata->gpio_base`; study notes should focus on cache vs live-register behavior and why outputs can be read without forcing resume.

## `sources/bpf-next/drivers/gpio/gpio-aspeed-sgpio.c`
- Purpose: Aspeed serial GPIO controller driver for AST24xx/25xx/26xx/27xx SGPIO hardware, modeling paired input/output serial lines and optional per-input IRQs.
- Important symbols/config: abstraction is split between per-generation low-level ops (`aspeed_sgpio_llops`) and pdata (`pin_mask`, config register offset); logical GPIO space doubles the configured external pin count because even offsets are inputs and odd offsets are outputs; IRQ valid-mask initialization strips out output-only odd lines.
- Dependencies/integration/risk/study notes: depends on clock rate, `ngpios`, and `bus-frequency` properties to program the SGPIO divider and enable register; generation 4 and 7 hardware have different register shapes; good study targets are the even/odd line model, generation-specific register access helpers, and reset-tolerance support via `PIN_CONFIG_PERSIST_STATE`.

## `sources/bpf-next/drivers/gpio/gpio-aspeed.c`
- Purpose: main Aspeed GPIO controller driver covering multiple SoC generations, with GPIO/IRQ/debounce support and optional coprocessor ownership arbitration for shared banks.
- Important symbols/config: `struct aspeed_gpio_config` captures generation-specific bank props, llops, debounce timer map, and whether write-latch caching (`dcache`) is required; helpers `have_gpio/have_input/have_output` mask holes in sparse banks; debounce allocation tracks timer sharing with `offset_timer[]` and `timer_users[]`; exported symbols expose coprocessor handshake and bank ownership APIs.
- Dependencies/integration/risk/study notes: integrates MMIO, pinctrl, runtime clock access for debounce timing, chained IRQ handling, and optional external coprocessor callbacks; this file is one of the most architecture-heavy pieces here, and the main study areas are generation-4 vs generation-7 low-level ops, debounce timer allocation policy, and command-source switching for ColdFire/ARM arbitration.

## `sources/bpf-next/drivers/gpio/gpio-ath79.c`
- Purpose: Atheros AR71xx/AR724x/AR913x/AR9340 GPIO controller driver built on `gpio_generic_chip`, with optional interrupt-controller support.
- Important symbols/config: basic data path uses `IN`, `SET`, `CLEAR`, and optionally inverted OE programming for `qca,ar9340-gpio`; IRQ handling manipulates `INT_ENABLE`, `INT_MASK`, `INT_TYPE`, `INT_POLARITY`, and tracks `both_edges` in software so polarity can be flipped after each interrupt.
- Dependencies/integration/risk/study notes: OF properties drive `ngpios` and whether interrupt support is enabled; both-edge emulation depends on reading current input state in the chained handler, so timing around rapid toggles is the main behavior to understand when studying this controller.

## `sources/bpf-next/drivers/gpio/gpio-bcm-kona.c`
- Purpose: Broadcom Kona GPIO driver with banked MMIO registers, per-pin lock/unlock hardware protection, debounce, and IRQ domain support.
- Important symbols/config: `struct bcm_kona_gpio_bank` tracks a per-pin unlock reference count because GPIO and IRQ users can independently require the same hardware pin to be unlocked; GPIO control is per-pin via `GPIO_CONTROL(gpio)`, while data/interrupt registers are per-bank; IRQs are mapped through a linear domain and serviced by one chained parent IRQ per bank.
- Dependencies/integration/risk/study notes: depends on OF compatible `"brcm,kona-gpio"` and a platform IRQ per bank; the lock/unlock reference-counting is the core integration nuance, because GPIO requests, IRQ requests, and bank reset all interact with protected hardware state.

## `sources/bpf-next/drivers/gpio/gpio-bd71815.c`
- Purpose: ROHM BD71815 GPO driver, exposing one or optionally two output-capable lines from the parent PMIC regmap.
- Important symbols/config: single register `BD71815_REG_GPO` carries both output value and drive mode; `set_config()` supports only open-drain vs push-pull; `init_valid_mask()` and probe both honor DT property `rohm,enable-hidden-gpo` to optionally expose a second physically awkward/usually-grounded pin.
- Dependencies/integration/risk/study notes: parent regmap and DT come from the MFD device, while devm lifetime is tied to the platform child; the comments explicitly warn about sysfs/valid-mask mismatch, which explains why probe also reduces `ngpio` unless the hidden pin is enabled.

## `sources/bpf-next/drivers/gpio/gpio-bd71828.c`
- Purpose: GPIO/GPO driver for BD71828, with three ordinary outputs plus one Hall-input-only line.
- Important symbols/config: per-pin output control registers start at `BD71828_REG_GPIO_CTRL1`; offset 3 (`HALL_GPIO_OFFSET`) is special-cased in `get()`, `set()`, `set_config()`, and `get_direction()` as input-only, reading from `BD71828_REG_IO_STAT`.
- Dependencies/integration/risk/study notes: depends only on parent regmap and platform child instantiation; runtime cannot inspect OTP pin mux choices, so the file assumes non-reserved non-Hall pins are usable outputs, making board description and reserved-range configuration important external context.

## `sources/bpf-next/drivers/gpio/gpio-bd72720.c`
- Purpose: GPIO/GPI/GPO driver for ROHM BD72720/BD79300-family PMICs, where actual pin mode depends on OTP settings described through firmware properties.
- Important symbols/config: `gpio_is_input` bitmap records which exposed pins are treated as GPIs; `bd72720_valid_mask()` parses string properties like `rohm,pin-dvs0`, `rohm,pin-exten0`, and `rohm,pin-fault_b` to decide which pins are valid and whether they are input or output; outputs use per-pin control registers, inputs for GPIO1/2 read status bits from `BD72720_REG_INT_ETC1_SRC`.
- Dependencies/integration/risk/study notes: integration is heavily DT-driven because OTP mode cannot be read back; `EPDEN` is always included in the valid mask in this file; study should focus on property parsing and the mixed input/output semantics across different pins.

## `sources/bpf-next/drivers/gpio/gpio-bd9571mwv.c`
- Purpose: small regmap-based GPIO driver for ROHM BD9571MWV-M / BD9574MWF-M, exposing two sleep-capable GPIO lines.
- Important symbols/config: direction and values live in separate PMIC registers (`BD9571MWV_GPIO_DIR`, `_OUT`, `_IN`); `direction_output()` writes the initial output level before setting direction; platform ID table distinguishes supported chip names but the visible logic is shared.
- Dependencies/integration/risk/study notes: depends on parent regmap and MFD child platform device; comment notes interrupts are not supported; error handling is minimal and `regmap_update_bits()` return values in direction setters are ignored, so that is one concrete point to verify if auditing robustness.

## `sources/bpf-next/drivers/gpio/gpio-blzp1600.c`
- Purpose: Blaize BLZP1600 MMIO GPIO controller using `gpio_generic_chip`, with optional interrupt-controller and input-debounce support.
- Important symbols/config: core register set is PL061-like (`DIR/SET/CLR/IDATA/IEN/IS/IBE/IEV/RIS/IM/MIS/IC/DB`); IRQ chip supports edge/level modes via `GPIO_IS_REG`, `GPIO_IBE_REG`, and `GPIO_IEV_REG`; `set_config()` maps `PIN_CONFIG_INPUT_DEBOUNCE` onto a simple enable bit per line in `GPIO_DB_REG`.
- Dependencies/integration/risk/study notes: platform device plus OF compatible `"blaize,blzp1600-gpio"`; interrupt support is enabled only if `interrupt-controller` is present and a parent IRQ exists; the naming of `GPIO_IM_REG` operations suggests mask semantics should be double-checked when tracing enable/disable paths.
