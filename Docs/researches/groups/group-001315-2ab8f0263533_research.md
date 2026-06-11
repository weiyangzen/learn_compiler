## `sources/bpf-next/drivers/gpio/gpio-viperboard.c`
- Purpose: USB-backed GPIO driver for Nano River Viperboard, exposing two 16-line gpiochips (`gpioa`, `gpiob`) via a platform child of the Viperboard MFD.
- Important symbols/config: `vprbrd_gpioa_msg` and `vprbrd_gpiob_msg` are the on-wire control messages; `gpioa_freq` module param maps to `gpioa_clk` in `vprbrd_gpio_init()`. GPIO A uses per-pin command messages; GPIO B uses bitmask/value updates.
- Dependencies: gpiolib, USB control transfers, `struct vprbrd` from `<linux/mfd/viperboard.h>`, shared transfer buffer `vb->buf`, and `vb->lock`.
- Integration role: `vprbrd_gpio_probe()` registers two gpiochips; runtime ops translate gpiolib direction/get/set into `usb_control_msg()` transactions using Viperboard-specific request codes.
- Risks/study notes: output state is shadowed in software (`gpioa_val`, `gpiob_val`) and returned for output pins instead of rereading hardware; many failures collapse to `-EREMOTEIO`; GPIO A direction/set path duplicates message assembly; GPIOb get returns raw `ret` on short read instead of normalizing to `-EREMOTEIO`.

## `sources/bpf-next/drivers/gpio/gpio-virtio.c`
- Purpose: VirtIO GPIO controller driver implementing GPIO line access and optional IRQ delivery over virtqueues.
- Important symbols/config: `struct virtio_gpio` owns request/event virtqueues; `_virtio_gpio_req()` serializes per-line requests with preallocated DMA-safe request/response buffers; IRQ support is gated by `VIRTIO_GPIO_F_IRQ`.
- Dependencies: virtio core, `uapi/linux/virtio_gpio.h`, gpiolib IRQ helpers, completions, per-line mutexes, and host-provided config fields `ngpio` and `gpio_names_size`.
- Integration role: probe reads device config, allocates line state, optionally installs a `gpio_irq_chip`, allocates VQs, marks device ready, fetches names, then registers a gpiochip.
- Risks/study notes: request path waits unconditionally for completion with no timeout; IRQ queuing relies on careful `queued/masked/disabled/update_pending/queue_pending` state transitions; `virtio_gpio_direction_output()` sets value before switching direction; name parsing trusts a host-provided string block and only guards overrun after advancing.

## `sources/bpf-next/drivers/gpio/gpio-virtuser.c`
- Purpose: configurable “virtual GPIO consumer” that requests GPIOs and exposes debugfs/configfs interfaces to inspect and manipulate them.
- Important symbols/config: debugfs per-line/per-array attributes (`direction`, `value`, `debounce`, `consumer`, `interrupts`, atomic variants); configfs hierarchy models devices, lookup groups, and lookup entries that become a `gpiod_lookup_table` plus software node.
- Dependencies: gpiolib consumer API, debugfs, configfs, platform devices, software fwnodes, `irq_work` for atomic-context helpers, and extensive use of cleanup/guard helpers.
- Integration role: `gpio_virtuser_probe()` requests GPIO arrays by IDs from OF properties or software-node property `gpio-virtuser,ids`; configfs activation creates a synthetic platform device named `gpio-virtuser` plus lookup table so the same probe path can bind.
- Risks/study notes: large surface area and many state machines; “atomic” debugfs operations are implemented by queuing `irq_work` and waiting synchronously; IRQ enable/disable in debugfs uses `request_threaded_irq()`/`free_irq()` keyed by an atomic irq slot; configfs mutability is blocked while a device is live via `configfs_depend_item_unlocked()`.

## `sources/bpf-next/drivers/gpio/gpio-visconti.c`
- Purpose: Toshiba Visconti memory-mapped GPIO driver with hierarchical IRQ support for up to 16 interrupt-capable lines.
- Important symbols/config: register set around `GPIO_DIR`, `GPIO_IDATA`, `GPIO_ODATA`, `GPIO_INTMODE`; `BASE_HW_IRQ` maps child GPIO IRQs 0..15 onto parent GIC IRQs 24..39.
- Dependencies: `gpio_generic_chip`, OF IRQ parent lookup/domain discovery, hierarchical irqdomain callbacks, spinlock-protected register updates.
- Integration role: probe maps registers, finds parent IRQ domain from DT, initializes a generic gpiochip, then wires `gpio_irq_chip` methods for child-to-parent hwirq translation and fwspec population.
- Risks/study notes: `visconti_gpio_irq_set_type()` programs both local polarity/mode and parent type; both `IRQ_TYPE_LEVEL_HIGH` and `IRQ_TYPE_LEVEL_LOW` propagate as parent level-high while local `GPIO_ODATA` selects polarity; only first 16 GPIOs are IRQ-capable.

## `sources/bpf-next/drivers/gpio/gpio-vx855.c`
- Purpose: gpiolib driver for the VIA VX855 southbridge’s mixed GPI/GPO/GPIO I/O-port-backed pins.
- Important symbols/config: three line classes are flattened into one gpiochip: 14 input-only GPIs, 13 output-only GPOs, 15 open-drain GPIOs; helper bit-mapping functions translate logical offsets to hardware bit positions.
- Dependencies: platform resources providing two I/O regions (`io_gpi`, `io_gpo`), port I/O (`inl/outl`), spinlock for output register serialization.
- Integration role: probe gets I/O resources from a parent MFD/platform device, tolerates ACPI owning the regions, configures a single gpiochip with names and `set_config`.
- Risks/study notes: direction semantics are hardware-specific and asymmetric; open-drain GPIO “input” is implemented by driving the output bit high; `.base = 0` requests a fixed global base, unlike newer dynamic-base drivers.

## `sources/bpf-next/drivers/gpio/gpio-wcd934x.c`
- Purpose: simple regmap-backed GPIO controller for Qualcomm WCD9340/WCD9341 audio codec GPIOs.
- Important symbols/config: only 5 pins (`WCD934X_NPINS`); direction is tracked in `WCD_REG_DIR_CTL_OFFSET`, values in `WCD_REG_VAL_CTL_OFFSET`, one bit per pin.
- Dependencies: parent device must expose a regmap via `dev_get_regmap()`, plus standard platform driver and gpiolib.
- Integration role: probe grabs the parent regmap, fills a minimal `gpio_chip`, and registers it as a sleeping GPIO controller.
- Risks/study notes: `wcd_gpio_get()` ignores the `regmap_read()` return value and returns whatever stayed in `value`; otherwise the driver is intentionally narrow and stateless.

## `sources/bpf-next/drivers/gpio/gpio-wcove.c`
- Purpose: Intel Whiskey Cove PMIC GPIO/IRQ driver, covering 13 physical GPIOs plus a larger virtual GPIO namespace (`WCOVE_VGPIO_NUM` = 94).
- Important symbols/config: control register encoding via `CTLI_*` and `CTLO_*` macros; IRQ updates are deferred through `bus_lock`/`bus_sync_unlock` using `update`, `intcnt`, and `set_irq_mask`.
- Dependencies: parent `intel_soc_pmic`, regmap, regmap IRQ domain lookup (`regmap_irq_get_virq()`), threaded nested IRQ handling, gpiolib IRQ helpers.
- Integration role: probe uses PMIC-shared regmap/IRQ data, registers a gpiochip with IRQ chip, requests the parent threaded IRQ, then clears PMIC mask bits to enable both GPIO interrupt groups.
- Risks/study notes: exported `ngpio` is 94 while many helpers return benign defaults for offsets outside `WCOVE_GPIO_NUM` (13), so callers must rely on gpiolib not to expose unusable lines incorrectly; IRQ status is polled/cleared manually in `wcove_gpio_irq_handler()`.

## `sources/bpf-next/drivers/gpio/gpio-winbond.c`
- Purpose: ISA/Super-I/O GPIO driver for Winbond/Nuvoton W83627UHG-family chips, configured almost entirely by module parameters.
- Important symbols/config: `struct winbond_gpio_params` controls SIO base, enabled ports, output mode, and whether firmware-owned multifunction pins may be overridden; `winbond_gpio_infos[]` describes each of the six GPIO ports plus conflict metadata.
- Dependencies: Super-I/O config space entry/exit sequence on I/O ports 0x2e/0x4e, ISA driver hooks, module parameters, gpiolib.
- Integration role: `match` probes candidate SIO bases and validates chip ID, `probe` enters config mode, enables/configures selected GPIO ports, then registers one gpiochip spanning only enabled ports.
- Risks/study notes: behavior depends heavily on module parameters and on multiplexed firmware-controlled functions; some conflicts only warn while others force-disable ports; port 2 pins tied to LED/beep/I2C are intentionally blocked unless explicitly allowed.

## `sources/bpf-next/drivers/gpio/gpio-wm831x.c`
- Purpose: Wolfson WM831x PMIC GPIO driver with IRQ mapping, pin configuration, optional debounce programming, and debugfs diagnostics.
- Important symbols/config: per-pin control register `WM831X_GPIO1_CONTROL + offset`; `wm831x_gpio_set_debounce()` repurposes GPIO function bits to encode only two supported debounce windows; `wm831x->has_gpio_ena` changes tristate semantics.
- Dependencies: WM831x MFD core APIs (`wm831x_reg_read`, `wm831x_set_bits`), IRQ domain from parent PMIC, optional platform data `gpio_base`.
- Integration role: platform child binds to the WM831x parent, clones `template_chip`, sets `ngpio` from `wm831x->num_gpio`, and registers via `devm_gpiochip_add_data()`.
- Risks/study notes: debounce is only legal when the pin is already in GPIO mode and only for narrow timing ranges; direction helpers rewrite function bits alongside direction/tristate; debug output exposes power-domain interpretation embedded in per-pin register layout.

## `sources/bpf-next/drivers/gpio/gpio-wm8350.c`
- Purpose: minimal GPIO driver for Wolfson WM8350 PMIC.
- Important symbols/config: GPIO direction is a bit in `WM8350_GPIO_CONFIGURATION_I_O`; level is in `WM8350_GPIO_LEVEL`; `.to_irq` is a simple arithmetic mapping off `wm8350->irq_base`.
- Dependencies: WM8350 MFD register helpers, parent platform data for optional `gpio_base`, sleeping reg accesses.
- Integration role: probe instantiates a 13-line gpiochip from a template and registers it as a platform child of the PMIC.
- Risks/study notes: no atomic direction/value programming for outputs, so `direction_output` clears direction first and then sets value; IRQ mapping fails with `-EINVAL` if the PMIC core did not allocate an IRQ base.

## `sources/bpf-next/drivers/gpio/gpio-wm8994.c`
- Purpose: GPIO support for WM8994-family codecs, including WM8958-specific line restrictions, pinconf output mode control, IRQ mapping, and debugfs function decoding.
- Important symbols/config: `wm8994_gpio_request()` rejects several offsets on WM8958; `WM8994_GPIO_1 + offset` stores direction, level, polarity, pull, output config, and alternate function selection.
- Dependencies: WM8994 MFD/core helpers, regmap IRQ data from the parent, optional platform data `gpio_base`.
- Integration role: probe clones `template_chip`, sets `ngpio = WM8994_GPIO_MAX`, and registers a sleeping gpiochip under the codec MFD.
- Risks/study notes: GPIO and alternate-function state share one register, so debugfs is important for interpretation; `.to_irq` delegates to `regmap_irq_get_virq()` rather than a fixed mapping; unsupported WM8958 pins are rejected at request time, not probe time.

## `sources/bpf-next/drivers/gpio/gpio-ws16c48.c`
- Purpose: ISA driver for the WinSystems WS16C48 48-line GPIO board using regmap and regmap-irq.
- Important symbols/config: paged register model (`POL_PAGE`, `ENAB_PAGE`, `INT_ID_PAGE`) selected through `WS16C48_PAGE_LOCK`; only first 24 lines support IRQs; gpiochip is built with `gpio-regmap`.
- Dependencies: ISA module-param device enumeration (`base[]`, `irq[]`), MMIO/I/O-port regmap, regmap IRQ chip callbacks for page switching and polarity/mask synchronization.
- Integration role: probe reserves I/O ports, creates regmap, initializes IRQ hardware state, registers a regmap IRQ chip, then registers a 48-line gpio-regmap controller whose IRQ domain comes from regmap-irq.
- Risks/study notes: IRQ handling correctness depends on the custom pre/post IRQ hooks holding the raw spinlock so page selection cannot race; only rising/falling single-edge polarity is directly programmable in `set_type_config`; no explicit both-edge emulation appears here despite `types_supported = IRQ_TYPE_EDGE_BOTH`.

## `sources/bpf-next/drivers/gpio/gpio-xgene-sb.c`
- Purpose: AppliedMicro X-Gene standby GPIO driver with a custom hierarchical IRQ domain layered over a parent interrupt controller.
- Important symbols/config: default geometry is 22 GPIOs with IRQ support on 6 lines starting at pin 8; `MPA_GPIO_SEL_LO` and `MPA_GPIO_INT_LVL` are programmed when a line becomes an IRQ.
- Dependencies: `gpio_generic_chip`, irqdomain hierarchy APIs, OF/ACPI support (`acpi_gpiochip_request_interrupts()`), parent IRQ domain derived from `platform_get_irq()`.
- Integration role: probe initializes generic data/set/dir registers, reads optional firmware properties (`apm,irq-start`, `apm,nr-irqs`, `apm,nr-gpios`), creates a child IRQ domain, attaches it to `gc.irq.domain`, and registers the gpiochip.
- Risks/study notes: `xgene_gpio_sb_to_irq()` bounds check uses `gpio > HWIRQ_TO_GPIO(priv, priv->nirq)`, which is easy to misread around inclusive/exclusive range; both-edge requests are collapsed to a parent rising-edge type while local hardware tracks polarity.

## `sources/bpf-next/drivers/gpio/gpio-xgene.c`
- Purpose: basic memory-mapped GPIO driver for the main X-Gene GPIO controller, with suspend/resume register save/restore.
- Important symbols/config: 3 banks × 16 GPIOs; `GPIO_SET_DR_OFFSET` register packs direction bits in low half and output data bits in upper half; `set_dr_val[]` caches bank state over suspend.
- Dependencies: platform MMIO resource, spinlock for RMW on `GPIO_SET_DR_OFFSET`, PM ops via `DEFINE_SIMPLE_DEV_PM_OPS`.
- Integration role: probe maps registers, fills a 48-line gpiochip with get/set/direction ops, stores driver data, and registers with gpiolib; built-in platform driver with OF/ACPI match.
- Risks/study notes: no IRQ support; driver assumes all three banks exist; `xgene_gpio_set()` returns `int` even though gpiolib `.set` is usually `void` in older code patterns, so this file reflects an int-returning callback style in this tree.

## `sources/bpf-next/drivers/gpio/gpio-xgs-iproc.c`
- Purpose: Broadcom iProc/XGS CCA GPIO controller driver with optional shared-parent interrupt support.
- Important symbols/config: generic MMIO gpiochip for DIN/DOUT/OUT_EN plus separate interrupt block registers (`INT_LEVEL`, `INT_EVENT`, masks, edge control); IRQ type determines whether a line is managed through level-mask or event-mask registers.
- Dependencies: `gpio_generic_chip`, shared IRQ request, spinlock-protected interrupt register updates, OF `ngpios` property.
- Integration role: probe initializes generic chip, optionally maps a second resource for the interrupt controller, enables the top-level GPIO interrupt bit in the CCA block, requests the shared parent IRQ, installs a `gpio_irq_chip`, and registers the gpiochip.
- Risks/study notes: edge-both is handled via `IRQ_TYPE_EDGE_BOTH` tests in ack/mask/unmask rather than explicit hardware both-edge programming; handler derives pending level interrupts by XORing DIN with programmed polarity; shared IRQ handling means spurious invocations are expected.

## `sources/bpf-next/drivers/gpio/gpio-xilinx.c`
- Purpose: driver for Xilinx xps/axi_gpio IP blocks, supporting one or two 32-bit channels, runtime PM/clock gating, and bank-wide interrupt demultiplexing.
- Important symbols/config: `map` bitmap translates logical GPIO numbering onto implemented hardware bits; `state` and `dir` are software shadows restored by `xgpio_save_regs()`; interrupt edge selection is software-emulated per pin using `last_irq_read`, `rising_edge`, and `falling_edge`.
- Dependencies: platform MMIO, optional clock, runtime PM, generic chained IRQ infrastructure, DT properties such as `xlnx,is-dual`, `xlnx,gpio-width`, `xlnx,dout-default`, `xlnx,tri-default`.
- Integration role: probe derives channel widths/defaults from firmware, initializes shadows, enables PM/clock, writes initial state/dir, optionally configures IP interrupt registers, then registers the gpiochip and irqchip.
- Risks/study notes: hardware only reports channel-level change interrupts, so per-pin edge semantics are reconstructed in software by comparing current data against `last_irq_read`; only rising/falling/both edge are supported, not level IRQs; suspend/resume behavior depends on wake configuration and runtime PM state.

## `sources/bpf-next/drivers/gpio/gpio-xlp.c`
- Purpose: Broadcom/Netlogic XLP GPIO driver with bitmap-based handling for up to 96 pins and chained IRQ support.
- Important symbols/config: per-feature registers are repeated every 32 pins; helpers compute register set via `(gpio / 32) * 4`; interrupt type/polarity are programmed separately through `gpio_intr_type` and `gpio_intr_pol`.
- Dependencies: platform MMIO, spinlock, gpio_irq_chip chained handler, ACPI matching.
- Integration role: probe maps resources, caches register base pointers, installs a 70-line gpiochip, configures IRQ chip and parent chained handler, then calls `gpiochip_add_data()`.
- Risks/study notes: `direction_output()` only enables output mode and does not write the requested `state`; `.base = 0` asks for a fixed global GPIO base; chained IRQ handler walks only currently enabled bits, which reduces scan cost but depends on accurate `gpio_enabled_mask` bookkeeping.

## `sources/bpf-next/drivers/gpio/gpio-xra1403.c`
- Purpose: SPI/regmap GPIO expander driver for the 16-bit Exar XRA1403.
- Important symbols/config: paired 8-bit register banks are addressed by `to_reg(base, offset)`; direction lives in `XRA_GCR`, output in `XRA_OCR`, state in `XRA_GSR`.
- Dependencies: SPI, regmap with 7 register bits plus 1 pad bit, optional reset GPIO, gpiolib debugfs support.
- Integration role: probe optionally deasserts reset via `reset-gpios`, initializes regmap, fills a 16-line sleeping gpiochip, and registers it.
- Risks/study notes: no IRQ support despite hardware interrupt registers being defined; debugfs dumps nearly the whole device register space, useful for bring-up; reset GPIO acquisition failure only warns, so the chip may remain in reset if board wiring/configuration is wrong.

## `sources/bpf-next/drivers/gpio/gpio-xtensa.c`
- Purpose: GPIO driver for the Xtensa LX4 GPIO32 coprocessor extension, exposing separate input-only (`impwire`) and output-only (`expstate`) chips.
- Important symbols/config: GPIO access is done with Xtensa-specific instructions (`read_impwire`, `rur.expstate`, `wrmsk_expstate`) after temporarily enabling coprocessor access through `CPENABLE`.
- Dependencies: Xtensa architecture support, optional coprocessor presence (`XCHAL_HAVE_CP`), platform device created by the driver itself at init time.
- Integration role: `xtensa_gpio_init()` registers a synthetic platform device and then the platform driver; probe registers two global gpiochips directly with `gpiochip_add_data()`.
- Risks/study notes: file explicitly states SMP incompatibility; no removal path for the statically registered gpiochips; chips are global/static objects, not per-device allocations.

## `sources/bpf-next/drivers/gpio/gpio-zevio.c`
- Purpose: reverse-engineered GPIO controller driver for LSI ZEVIO SoCs.
- Important symbols/config: 32 GPIOs divided into four 8-pin sections with repeated register windows; direction bit meaning is inverted relative to many controllers (`I/O = 1/0`).
- Dependencies: platform MMIO, spinlock-protected register access, OF matching.
- Integration role: probe clones a template gpiochip, generates a label from firmware node, maps registers, registers the chip, then proactively masks all section interrupts.
- Risks/study notes: IRQ support is intentionally stubbed out (`to_irq()` returns `-ENXIO`) due to “weird lockups”; base is fixed at 0; the comments are the main hardware documentation, so this file is important for layout understanding.

## `sources/bpf-next/drivers/gpio/gpio-zynq.c`
- Purpose: full-featured GPIO + IRQ + PM driver for Xilinx Zynq, ZynqMP, Versal, and PMC GPIO blocks with per-platform bank geometry.
- Important symbols/config: `struct zynq_platform_data` encodes bank ranges and quirks (`ZYNQ_GPIO_QUIRK_IS_ZYNQ`, `GPIO_QUIRK_DATA_RO_BUG`, `GPIO_QUIRK_VERSAL`); masked data writes use `DATA_LSW/MSW`; IRQ type is programmed with `INTTYPE`, `INTPOL`, `INTANY`.
- Dependencies: platform MMIO, clock, runtime PM, chained parent IRQ, OF match data, gpiolib IRQ resource hooks.
- Integration role: probe selects platform definition from firmware match, maps registers, gets clock/IRQ, disables all bank interrupts, sets up a gpiochip plus irqchip, enables wake capability, and relies on runtime PM for request/free and system suspend.
- Risks/study notes: the “data_ro bug” quirk changes which data register is trusted on certain banks/platforms; bank iteration for Versal/PMC deliberately skips unused bank indices; separate immutable edge and level irqchips are swapped at runtime by `zynq_gpio_set_irq_type()`.

## `sources/bpf-next/drivers/gpio/gpio-zynqmp-modepin.c`
- Purpose: exposes ZynqMP PS boot mode pins as a 4-line GPIO controller backed by platform firmware calls, not direct MMIO.
- Important symbols/config: `MODE_PINS = 4`; `zynqmp_pm_bootmode_read()`/`write()` access a packed firmware-controlled register where bits `[0:3]` select output mode, `[4:7]` reflect inputs, and `[8:11]` hold output values.
- Dependencies: Xilinx firmware PM API, platform driver, gpiolib.
- Integration role: probe allocates a bare `gpio_chip`, wires simple get/set/direction ops, and registers it as a dynamic-base gpiochip.
- Risks/study notes: `direction_input()` is a no-op, so input mode is only implicit when output-enable bits remain clear; `set_value()` reads bootmode state but ignores the read return code before composing the write; semantics are firmware-mediated, so latency/error behavior comes from the PM API rather than MMIO.
