## `sources/bpf-next/drivers/gpio/gpio-hisi.c`
- Purpose: HiSilicon platform GPIO controller driver using `gpio_generic_chip`, with optional per-line IRQ support and debounce configuration.
- Important symbols/configuration: register offsets for set/clear style MMIO programming; `struct hisi_gpio`; `hisi_gpio_set_config()` only supports `PIN_CONFIG_INPUT_DEBOUNCE`; `hisi_gpio_irq_set_type()` programs edge/level polarity plus special dual-edge registers; probe insists on exactly one child node and uses child `ngpios`.
- Dependencies/integration: platform driver with ACPI (`HISI0184`) and OF (`hisilicon,ascend910-gpio`) matching; relies on generic GPIO helpers, gpio irqchip plumbing, child firmware node properties, and parent platform IRQ.
- Risks/study notes: driver assumes a single port/controller child and silently clamps line count to 32; dual-edge configuration has hardware priority quirks handled explicitly; `irq > 0` gates irq init, so IRQ 0 is treated as absent; worth tracing how child-node enumeration maps to future multi-port variants.

## `sources/bpf-next/drivers/gpio/gpio-hlwd.c`
- Purpose: Nintendo Wii Hollywood GPIO driver using big-endian generic GPIO registers and emulated edge interrupts over level-triggered hardware.
- Important symbols/configuration: `struct hlwd_gpio`; `HW_GPIOB_*` register bank is used exclusively; `hlwd_gpio_irq_setup_emulation()` flips trigger level to emulate rising/falling/both edges; `GPIO_GENERIC_BIG_ENDIAN_BYTE_ORDER` is set in generic-chip config.
- Dependencies/integration: OF-only platform driver (`nintendo,hollywood-gpio`); optional interrupt support is enabled only if DT has `interrupt-controller`; uses `gpio_generic_chip_init()` and chained parent IRQ handling.
- Risks/study notes: driver writes `HW_GPIO_OWNER = 0xffffffff` before generic init, so ownership side effects are fundamental; edge IRQ emulation depends on lock-protected read/modify/write of interrupt-level registers; probe defaults `ngpios` to 32 if property missing.

## `sources/bpf-next/drivers/gpio/gpio-htc-egpio.c`
- Purpose: GPIO/IRQ expander driver for HTC board CPLD EGPIO blocks with platform-data-defined register layout and line direction.
- Important symbols/configuration: `struct egpio_info` captures bus width, register width, IRQ ack semantics, chained IRQ, and per-chip metadata; `egpio_bit()`/`egpio_pos()` translate logical offsets into packed register positions; output values are cached in software and restored on resume.
- Dependencies/integration: platform-data-driven driver via `struct htc_egpio_platform_data`; directly registers multiple `gpio_chip` instances; IRQ support is legacy-style with `irq_start`, `irq_set_chip_and_handler()`, and chained parent IRQ.
- Risks/study notes: probe does not check `gpiochip_add_data()` return value; interrupt masking is software-only (`irqs_enabled`) because hardware apparently cannot mask proactively; correctness depends heavily on platform data for bus width, reg width, initial values, and IRQ numbering.

## `sources/bpf-next/drivers/gpio/gpio-i8255.c`
- Purpose: shared library for Intel 8255 PPI devices, exposing one or more PPIs as a regmap-backed gpiochip.
- Important symbols/configuration: `I8255_NGPIO = 24`; `i8255_direction_mask()` handles port C nibble-granular direction bits; `i8255_ppi_init()` puts each PPI into mode-set output mode and zeros outputs; `i8255_reg_mask_xlate()` maps global GPIO offsets to regmap register/mask pairs.
- Dependencies/integration: exported helper `devm_i8255_regmap_register()` builds a `gpio_regmap_config`; expects caller-provided `regmap`, `parent`, optional names, and optional IRQ domain.
- Risks/study notes: helper assumes regmap caching and non-volatile control registers as documented in the header; initialization forces all ports to outputs low, which is a visible hardware side effect; multi-PPI addressing uses fixed 4-register strides.

## `sources/bpf-next/drivers/gpio/gpio-i8255.h`
- Purpose: public interface for the i8255 regmap-backed GPIO helper.
- Important symbols/configuration: `struct i8255_regmap_config` requires `parent`, `map`, and `num_ppi`; optional `names` and `domain`; macro `i8255_volatile_regmap_range(_base)` marks only data ports volatile.
- Dependencies/integration: consumed by concrete drivers wrapping an 8255 through regmap; paired with exported `devm_i8255_regmap_register()`.
- Risks/study notes: header explicitly documents cache expectations, so callers must shape regmap volatility correctly or direction/data semantics may break.

## `sources/bpf-next/drivers/gpio/gpio-ich.c`
- Purpose: Intel ICH/Avoton GPIO driver for LPC I/O-space GPIO blocks across several chipset generations.
- Important symbols/configuration: chipset behavior is described by `struct ichx_desc`; register offsets differ for classic ICH and Avoton; global singleton `ichx_priv` holds chip state, cached output levels, and resources; request/get hooks specialize ICH6/3100 quirks and GPE0-based input reads.
- Dependencies/integration: platform driver fed by `struct lpc_ich_info` platform data; uses I/O port resources rather than MMIO; registers one gpiochip with optional PM/GPE0 region access.
- Risks/study notes: singleton design means only one active instance is expected; many operations rely on BIOS-programmed `USE_SEL`; `use_outlvl_cache` compensates for hardware that cannot read back outputs; availability is group-based via `use_gpio` bitmask, not per-line discovery.

## `sources/bpf-next/drivers/gpio/gpio-idio-16.c`
- Purpose: regmap-backed GPIO library for ACCES IDIO-16 boards, including regmap-IRQ integration.
- Important symbols/configuration: 32 GPIOs split into 16 outputs and 16 inputs; `idio_16_reg_mask_xlate()` maps outputs to even-offset data registers and inputs to odd-offset ones; `idio_16_handle_mask_sync()` enables/disables device IRQ globally based on aggregate mask transitions; `fixed_direction_output` fixes GPIO 0-15 as outputs.
- Dependencies/integration: exported `devm_idio_16_regmap_register()` creates both regmap IRQ chip and gpio-regmap instance; caller provides `regmap_irqs`, `irq`, and flags like `no_status` / `filters`.
- Risks/study notes: IRQ enable is coarse-grained, not per-line hardware masking; optional input filters are globally disabled when `filters` is true; GPIO names are hardcoded user-facing labels.

## `sources/bpf-next/drivers/gpio/gpio-idio-16.h`
- Purpose: public configuration header for the IDIO-16 regmap GPIO library.
- Important symbols/configuration: `struct idio_16_regmap_config` bundles parent device, regmap, IRQ descriptors/count, physical IRQ line, and booleans for missing status register or input filters.
- Dependencies/integration: consumed by concrete board drivers that instantiate the shared helper in `gpio-idio-16.c`.
- Risks/study notes: IRQ descriptor array is mandatory in the implementation, so callers must provide a coherent regmap-IRQ layout even if hardware is simple.

## `sources/bpf-next/drivers/gpio/gpio-idt3243x.c`
- Purpose: GPIO plus interrupt-controller driver for IDT/Renesas 79RC3243x.
- Important symbols/configuration: `struct idt_gpio_ctrl` holds separate PIC and GPIO register bases plus `mask_cache`; `idt_gpio_dispatch()` reads PIC pending bits, masks out cached-disabled lines, and forwards to per-line virqs; only level-triggered IRQ types are accepted.
- Dependencies/integration: OF platform driver (`idt,32434-gpio`); uses `gpio_generic_chip_init()` for data/dir access and optional `interrupt-controller` property to enable irqchip setup with a parent IRQ and separate `"pic"` resource.
- Risks/study notes: ACK writes `~BIT(hwirq)` to `IDT_GPIO_ISTAT`, which is hardware-specific and worth validating against register semantics; pending dispatch uses `irq_find_mapping()` rather than domain helper; IRQ mode support is limited to levels.

## `sources/bpf-next/drivers/gpio/gpio-imx-scu.c`
- Purpose: exposes a small fixed set of SCU-managed i.MX8 board resources as output GPIOs via SCU firmware calls.
- Important symbols/configuration: `scu_rsrc_arr[]` maps 8 GPIO offsets to `IMX_SC_R_BOARD_R*`; `imx_scu_gpio_get()`/`set()` call `imx_sc_misc_get_control()` and `imx_sc_misc_set_control()` under a mutex; `get_direction()` always reports output.
- Dependencies/integration: OF platform driver (`fsl,imx8qxp-sc-gpio`); depends on IMX SCU IPC handle acquisition and firmware resource-manager APIs rather than MMIO.
- Risks/study notes: no direction switching or IRQ support; offset space is strictly bounded by the static resource array; failures come back as firmware transport/control errors, not raw register state.

## `sources/bpf-next/drivers/gpio/gpio-it87.c`
- Purpose: GPIO driver for IT87xx Super I/O chips using Super-I/O config space plus direct I/O port access.
- Important symbols/configuration: global singleton `it87_gpio_chip`; `superio_enter()/exit()` implement the configuration unlock sequence; chip type switch in init picks `io_base`, register ranges, simple-I/O support, and GPIO count; labels are dynamically generated as `it87_gpXY`.
- Dependencies/integration: module init scans Super-I/O ID registers directly on `REG/VAL` ports, then registers a gpiochip and reserves the GPIO I/O region; not a platform driver.
- Risks/study notes: uses non-devm raw resource management and manual cleanup; only one chip instance is supported; request path forces simple-I/O and input mode on export; behavior depends on undocumented per-chip register layouts baked into the switch.

## `sources/bpf-next/drivers/gpio/gpio-ixp4xx.c`
- Purpose: Intel IXP4xx SoC GPIO driver with irqdomain hierarchy and optional clock-output configuration on GPIO 14/15.
- Important symbols/configuration: generic-chip config uses `GPOUT`, `GPOE`, `GPIN`; interrupt style is programmed through 3-bit fields in `GPIT1/2`; `irq_edge` bitmap tracks which lines are edge-triggered so unmask can ACK level IRQs only; `child_to_parent_hwirq()` maps GPIO child lines to CPU IRQs.
- Dependencies/integration: OF platform driver (`intel,ixp4xx-gpio`); depends on parent IRQ domain lookup from DT; uses raw read/write due to endianness peculiarities and sets `GPIO_GENERIC_BIG_ENDIAN_BYTE_ORDER` only on big-endian kernels.
- Risks/study notes: only GPIO lines 0..12 are mapped to parent IRQs; chip base is hard-coded to 0 for legacy compatibility; device-tree booleans for clock outputs can repurpose GPIO 14/15 away from GPIO use.

## `sources/bpf-next/drivers/gpio/gpio-janz-ttl.c`
- Purpose: GPIO output driver for Janz MODULbus VMOD-TTL module, modeling three latched output ports as 20 GPIOs.
- Important symbols/configuration: `ttl_setup_device()` resets hardware, configures open-drain mode, forces all ports to outputs, zeros them, then enables ports; shadow bytes (`porta_shadow`, etc.) are authoritative for reads; all set operations write big-endian 16-bit port registers.
- Dependencies/integration: simple platform driver named `janz-ttl`; depends on Janz platform data existing but does not actually consume fields beyond presence check; uses one MMIO resource.
- Risks/study notes: no input or direction-change support despite the generic GPIO interface; `get` returns software shadow rather than hardware state; initialization has immediate electrical effects by driving all outputs low.

## `sources/bpf-next/drivers/gpio/gpio-kempld.c`
- Purpose: Kontron PLD GPIO driver with optional nested IRQ support and batched bit operations over PLD mutex-protected register accesses.
- Important symbols/configuration: `out_lvl_reg` switches between shared level register and dedicated output-level register depending on PLD spec version; `kempld_gpio_pincount()` infers pin count by probing event register behavior; IRQ state is staged in `ien`, `evt_low_high`, `evt_lvl_edge` and committed in `irq_bus_sync_unlock`.
- Dependencies/integration: platform child under KEMPLD MFD; uses `kempld_read/write{8,16}` and MFD mutex helpers; optional legacy IRQ can be overridden by module parameter `gpio_irq`.
- Risks/study notes: pin count detection is clever but hardware-dependent; IRQ setup only proceeds if BIOS-programmed IRQ register is valid; `handle_nested_irq()` is used from a threaded parent handler, so child IRQ latency includes I/O locking.

## `sources/bpf-next/drivers/gpio/gpio-latch.c`
- Purpose: virtual GPIO output expander implemented by replaying a shadow bitmap through a set of data GPIOs and per-latch clock GPIOs.
- Important symbols/configuration: `gpio_latch_set_unlocked()` updates shadow bits for one latch-width slice, drives all `latched` lines, waits `setup-duration-ns`, toggles one `clk` GPIO, then waits `clock-duration-ns`; locking is mutex or spinlock depending on `gpiod_cansleep()` for underlying lines.
- Dependencies/integration: OF platform driver (`gpio-latch`); requires `clk` and `latched` GPIO arrays plus optional timing properties.
- Risks/study notes: no readback path and `get_direction()` always reports output; delays are capped at `DURATION_NS_MAX` to remain atomic-safe, so hardware needing longer timings is unsupported; every single line update rewrites all latched inputs of the selected latch.

## `sources/bpf-next/drivers/gpio/gpio-line-mux.c`
- Purpose: virtual input-only gpiochip that reads multiple logical lines by selecting a mux state then sampling one physical GPIO.
- Important symbols/configuration: `gpio-line-mux-states` property defines logical-to-mux-state mapping; `gpio_lmux_gpio_get()` selects a state with `mux_control_select_delay()`, reads `muxed_gpio`, then deselects; `MUX_SELECT_DELAY_US` is fixed at 100 µs.
- Dependencies/integration: OF platform driver (`gpio-line-mux`); depends on mux consumer API and one GPIO descriptor named `"muxed"`.
- Risks/study notes: no caching or locking around mux use, so serialization relies on mux framework semantics and gpiochip call patterns; all lines are input-only; property count of zero is rejected.

## `sources/bpf-next/drivers/gpio/gpio-ljca.c`
- Purpose: GPIO and IRQ driver for Intel La Jolla Cove Adapter USB-attached GPIO functionality using LJCA command packets.
- Important symbols/configuration: packet format is `struct ljca_gpio_packet`; separate transfer commands exist for config/read/write/irq mask; `connect_mode[]` caches per-pin bias/interrupt mode bits; IRQs are delivered asynchronously via `ljca_register_event_cb()` and re-enabled later in workqueue context.
- Dependencies/integration: auxiliary driver `"usb_ljca.ljca-gpio"`; depends on `struct ljca_gpio_info` platform data, USB-side `ljca_transfer()`, and event callback registration.
- Risks/study notes: direction state is tracked in `output_enabled` bitmap rather than read from hardware; IRQ unmask/mask only changes software bitmaps until `irq_bus_sync_unlock()` pushes state; workqueue re-enables IRQs after events, so lost-event behavior depends on firmware semantics.

## `sources/bpf-next/drivers/gpio/gpio-logicvc.c`
- Purpose: small regmap-based GPIO driver exposing LogiCVC control bits as output GPIOs.
- Important symbols/configuration: offsets 0-4 map into `LOGICVC_CTRL_REG` starting at bit 11, offsets 5-8 map into `LOGICVC_POWER_CTRL_REG`; `logicvc_gpio_offset()` centralizes this translation; pins are effectively output-only.
- Dependencies/integration: OF platform driver (`xylon,logicvc-3.02.a-gpio`); prefers parent syscon regmap, otherwise creates a private MMIO regmap from its own resource.
- Risks/study notes: driver has no input-direction implementation and `direction_output()` simply writes value; total GPIO count is fixed to 9 from two discontiguous register fields; fallback private regmap max register depends on resource size.

## `sources/bpf-next/drivers/gpio/gpio-loongson-64bit.c`
- Purpose: multi-variant Loongson 64-bit GPIO driver covering both bit-control and byte-control register layouts, with optional interrupt support.
- Important symbols/configuration: variant behavior lives in `struct loongson_gpio_chip_data`; `BIT_CTRL_MODE` uses generic-chip helpers, `BYTE_CTRL_MODE` uses explicit per-pin byte accesses; `loongson_gpio_to_irq()` directly enables hardware interrupt for a line before returning a platform IRQ; LS2K0300 has a dedicated chained irq handler and irqchip.
- Dependencies/integration: OF and ACPI platform driver with many variant match entries; optional reset control is deasserted in probe; IRQ setup pulls one or more platform IRQs depending on variant metadata.
- Risks/study notes: `to_irq()` has side effects by enabling interrupts; some variants expose `inten_offset` without a child irqchip and depend on platform IRQ-per-pin wiring; LS2K0300 handler explicitly works around false status bits by checking enable bits too.

## `sources/bpf-next/drivers/gpio/gpio-loongson.c`
- Purpose: minimal Loongson-2F/3A/3B GPIO driver using architecture-provided global registers/macros.
- Important symbols/configuration: `LOONGSON_GPIODATA` read/write register carries outputs in low bits and inputs offset by `LOONGSON_GPIO_IN_OFFSET`; `LOONGSON_GPIOIE` bit controls input-vs-output direction; GPIO count is compile-time selected between 4 and 16.
- Dependencies/integration: platform driver self-instantiated at `postcore_initcall`; depends on architecture header `loongson.h` for register macros rather than discovered resources.
- Risks/study notes: fixed base `0` and manual `gpiochip_add_data()` without devm; no IRQ support; locking is a single global spinlock around register accesses.

## `sources/bpf-next/drivers/gpio/gpio-loongson1.c`
- Purpose: Loongson-1 SoC GPIO controller using generic GPIO MMIO helpers plus request/free hooks to program pin mux ownership.
- Important symbols/configuration: request sets `GPIO_CFG` bit, free clears it; generic-chip config maps `GPIO_DATA`, `GPIO_OUTPUT`, and `GPIO_DIR`; `ngpio` is deliberately set to `0` so gpiolib derives actual line count from firmware `ngpios`.
- Dependencies/integration: OF platform driver (`loongson,ls1x-gpio`); uses one MMIO resource and `gpio_generic_chip_init()`.
- Risks/study notes: `request()`/`free()` mutate shared `GPIO_CFG`, so mux ownership is tightly coupled to gpio reservation; no explicit IRQ support; probe reports final pin count only after gpiochip registration.

## `sources/bpf-next/drivers/gpio/gpio-lp3943.c`
- Purpose: GPIO driver for LP3943 LED/GPIO expander, reusing pin-mux registers to emulate GPIO direction and value operations.
- Important symbols/configuration: 16 GPIOs; `input_mask` tracks software-known direction because hardware lacks a separate direction register; `lp3943_gpio_set_mode()` writes mux fields from `lp3943->mux_cfg`; input status comes from `GPIO_A/B` registers while output state is inferred from mux mode encodings.
- Dependencies/integration: platform child under LP3943 MFD; uses parent `struct lp3943` accessors and mux table.
- Risks/study notes: `get()` correctness depends on `input_mask` staying coherent with all direction changes; output readback fails with `-EINVAL` if mux register contains a non-GPIO output mode; request/free serialize ownership via `lp3943->pin_used`.

## `sources/bpf-next/drivers/gpio/gpio-lp873x.c`
- Purpose: output-only GPIO driver for two LP873x PMIC GPO lines.
- Important symbols/configuration: 4 bits per GPO in `LP873X_REG_GPO_CTRL`; offset 1 requires switching `CLKIN_PIN_SEL` mux in `LP873X_REG_CONFIG`; `set_config()` toggles open-drain vs push-pull by updating the OD bit within each 4-bit slot.
- Dependencies/integration: platform driver `lp873x-gpio` under LP873x MFD with parent regmap access.
- Risks/study notes: no input support by design; request path is where mux ownership is established, so consumers that never request may see wrong pin function; direction_output and set share the same output-value bit programming pattern.

## `sources/bpf-next/drivers/gpio/gpio-lp87565.c`
- Purpose: GPIO driver for three LP87565 PMIC pins with configurable direction and drive type.
- Important symbols/configuration: values come from `LP87565_REG_GPIO_IN/OUT/CONFIG`; request forces `PIN_FUNCTION` bits so GPIO mode wins over EN1/2/3 alternate functions; `set_config()` maps open-drain/push-pull to OD bits using `__ffs(LP87565_GPIO1_OD)`.
- Dependencies/integration: platform driver `lp87565-q1-gpio` under LP87565 MFD, using parent regmap.
- Risks/study notes: request only accepts offsets 0..2 and fails otherwise; direction state is read live from hardware, unlike some other PMIC drivers here; muxing side effect is per-request.

## `sources/bpf-next/drivers/gpio/gpio-lpc18xx.c`
- Purpose: GPIO driver for NXP LPC18xx/43xx with optional hierarchical GPIO pin interrupt controller support.
- Important symbols/configuration: GPIO data is byte-addressable per pin, while direction is per-port in `LPC18XX_REG_DIR(n)`; `lpc18xx_gpio_pin_ic` models an 8-line separate interrupt block using a hierarchy domain mapped onto NVIC IRQs 32..39; irqchip logic distinguishes level-vs-edge enable registers.
- Dependencies/integration: OF platform driver (`nxp,lpc1850-gpio`); requires enabled clock; optional `"gpio-pin-ic"` resource and IRQ parent domain for pin interrupts.
- Risks/study notes: pin interrupt controller registration is best-effort and probe continues without it; `lpc18xx_gpio_pin_ic_set_type()` only adjusts hardware mode, not child handler type; remove must explicitly drop the created irq domain.

## `sources/bpf-next/drivers/gpio/gpio-lpc32xx.c`
- Purpose: multi-bank LPC32xx GPIO driver covering normal GPIO banks plus special P3 input-only and output-only groups.
- Important symbols/configuration: six statically defined `lpc32xx_gpio_chip` instances represent `gpio_p0`, `gpio_p1`, `gpio_p2`, `gpio_p3`, `gpi_p3`, and `gpo_p3`; helper macros capture irregular P3 input bit mapping; bank-specific direction/get/set functions reflect hardware asymmetry.
- Dependencies/integration: OF platform driver (`nxp,lpc3220-gpio`); all banks share one MMIO resource and are individually registered.
- Risks/study notes: `to_irq()` stubs all return `-ENXIO`, so no interrupt integration is present; probe ignores return values from `devm_gpiochip_add_data()`; several chips have fixed bases, so global numbering is static and non-dynamic.

## `sources/bpf-next/drivers/gpio/gpio-macsmc.c`
- Purpose: Apple SMC PMU GPIO driver exposing up to 64 SMC `gPxx` keys as GPIOs.
- Important symbols/configuration: low-level commands like `CMD_INPUT`, `CMD_OUTPUT`, `CMD_PINMODE`, `CMD_IRQ_MODE`, and `CMD_CONFIG` are encoded into 32-bit SMC transactions; valid-mask discovery binary-searches the SMC keyspace to find the first GPIO key, then scans contiguous `gP00..gPff` keys; direction detection falls back from `CMD_PINMODE` to `CMD_IRQ_MODE`.
- Dependencies/integration: platform driver under Apple SMC MFD (`apple,smc-gpio`); depends on `apple_smc_rw_u32()`, `apple_smc_write_u32()`, and key enumeration APIs.
- Risks/study notes: mode changes and IRQs are explicitly not implemented; `set()` writes output values without first forcing output mode; valid mask depends on SMC key ordering and contiguous GPIO key layout.

## `sources/bpf-next/drivers/gpio/gpio-madera.c`
- Purpose: GPIO support for Cirrus Logic Madera codecs/PMICs, backed by codec regmap registers.
- Important symbols/configuration: each GPIO consumes two control registers with stride 2; direction is in `MADERA_GPIOx_CTRL_2`, level in `CTRL_1`; chip `ngpio` is selected by `madera->type`, and optional fixed base comes from `madera->pdata.gpio_base`.
- Dependencies/integration: platform driver under Madera MFD; after gpiochip registration it also adds an explicit pin range to `"madera-pinctrl"` because GPIO-to-pin mapping is fixed.
- Risks/study notes: unknown `madera->type` is fatal; `gpiochip_add_pin_range()` is not devm-managed and failure after gpiochip registration returns error; usable only alongside the matching pinctrl driver as noted by `MODULE_SOFTDEP`.

## `sources/bpf-next/drivers/gpio/gpio-max3191x.c`
- Purpose: SPI GPIO input driver for daisy-chained MAX3191x 24V digital input serializers, with optional status-byte diagnostics and debounce pin control.
- Important symbols/configuration: supports 8-bit mode and 16-bit mode (`STATUS_BYTE_DISABLED/ENABLED`); `max3191x_readout_locked()` reads the whole chain, checks CRC8, overtemperature, and undervoltage, and optionally samples external fault GPIOs; debounce is configured through optional `maxim,db0`/`maxim,db1` GPIOs based on requested debounce ranges.
- Dependencies/integration: SPI driver with OF and SPI ID tables; requires one SPI transfer spanning the entire daisy chain; optional GPIO arrays configure `modesel`, `fault`, and debounce pins.
- Risks/study notes: any fault on a chip causes reads from that chip to return `-EIO` while allowing other chips to work; fault-pin handling assumes either a single shared pin or one per chip; probe silently ignores malformed optional GPIO arrays by returning `NULL` from helper paths.

## `sources/bpf-next/drivers/gpio/gpio-max7300.c`
- Purpose: I2C transport wrapper for the generic MAX730x GPIO expander core.
- Important symbols/configuration: defines SMBus byte-data read/write helpers and passes them into a heap-allocated `struct max7301`; probe requires `I2C_FUNC_SMBUS_BYTE_DATA`.
- Dependencies/integration: I2C driver `max7300`; actual GPIO logic lives in `__max730x_probe()` / `__max730x_remove()` from `gpio-max730x.c`.
- Risks/study notes: functionality is thin by design; behavior differences from MAX7301 are transport-level only here.

## `sources/bpf-next/drivers/gpio/gpio-max7301.c`
- Purpose: SPI transport wrapper for the generic MAX730x expander core.
- Important symbols/configuration: SPI operations use 16-bit words, with reads done via two-transfer `spi_write_then_read()` sequences and writes as single 16-bit commands; probe forces `bits_per_word = 16`.
- Dependencies/integration: SPI driver `max7301`; generic state machine and gpiochip registration are delegated to `__max730x_probe()`.
- Risks/study notes: correct SPI controller support for 16-bit words is mandatory; protocol comments document the device timing/transfer framing and are central for debugging bus captures.

## `sources/bpf-next/drivers/gpio/gpio-max730x.c`
- Purpose: shared GPIO expander core for MAX7300/MAX7301, implementing direction, get/set, register caching, and initial configuration.
- Important symbols/configuration: first 4 hardware pins are skipped, so logical offsets are shifted by `+4`; `port_config[]` caches 2-bit per-pin mode fields; `input_pullup_active` decides between pull-up/no-pull input mode; `__max7301_set()` caches output levels in `out_level`.
- Dependencies/integration: exported `__max730x_probe()` and `__max730x_remove()` are consumed by I2C and SPI wrappers; optional platform data supplies base number and pull-up bitmap.
- Risks/study notes: initialization writes all ports as inputs, using cached `0xAA` register images to avoid illegal zero values per datasheet; there is no IRQ implementation despite device capability mention in file comment; output readback is software-cached, not hardware-read.

## `sources/bpf-next/drivers/gpio/gpio-max732x.c`
- Purpose: GPIO expander driver for MAX732x/MAX7319 I2C parts, including mixed input/output/open-drain port layouts and optional IRQ support.
- Important symbols/configuration: per-model capabilities are packed into `max732x_features[]`; `max732x_setup_gpio()` decodes those 2-bit port descriptors into `dir_input`, `dir_output`, and group-A mask; output state is shadowed in `reg_out[2]`; optional IRQ support uses either merged or independent mask semantics depending on model.
- Dependencies/integration: I2C driver with OF and I2C ID tables; some 16-port parts need a second dummy I2C client for the other address block; platform data is optional under OF and only supplies `gpio_base`.
- Risks/study notes: interrupt code is compile-time gated by `CONFIG_GPIO_MAX732X_IRQ`; open-drain lines are treated as both input and output and direction-input is implemented by driving high; address decoding rejects clients not in the expected `0x50/0x60` address groups.

## `sources/bpf-next/drivers/gpio/gpio-max7360.c`
- Purpose: regmap/gpio-regmap driver for MAX7360 GPIO and GPO-capable keypad-column functions, with optional per-port IRQ integration.
- Important symbols/configuration: two logical variants are selected via OF match data: port GPIOs vs keypad-column GPOs; `max7360_set_gpos_count()` repurposes some keypad columns as GPIO outputs through the `MAX7360_REG_DEBOUNCE` `MAX7360_PORTS` field; GPIO outputs are written through PWM duty-cycle registers, requiring custom `reg_mask_xlate()`.
- Dependencies/integration: platform driver under MAX7360 MFD with parent regmap; GPIO-port variant can build a custom `regmap_irq_chip` if `interrupt-controller` is present.
- Risks/study notes: number of usable GPOs depends on parent `keypad,num-columns`; IRQ mask sync loops over every pin and updates per-port config registers individually; column/GPO repartition changes keypad behavior, so this driver is tightly coupled to keypad configuration.

## `sources/bpf-next/drivers/gpio/gpio-max77620.c`
- Purpose: GPIO and nested IRQ driver for MAX77620/MAX20024 PMIC GPIO block.
- Important symbols/configuration: one register per GPIO line (`MAX77620_REG_GPIO0 + offset`); software tracks `irq_type[]` and `irq_enabled[]`, then programs per-line interrupt fields in `irq_bus_sync_unlock`; `set_config()` supports push-pull/open-drain and quantized debounce values.
- Dependencies/integration: platform driver under MAX77620 MFD; requests a parent IRQ and handles level-2 PMIC GPIO status register by dispatching nested child IRQs.
- Risks/study notes: only edge IRQ types are accepted; irq init explicitly disables all hardware GPIO interrupts to clean up bootloader leftovers; `get()` returns either input or output value depending on current direction bit in hardware.

## `sources/bpf-next/drivers/gpio/gpio-max77650.c`
- Purpose: single-line GPIO driver for MAX77650/77651 charger PMIC, with optional IRQ exposure through `to_irq()`.
- Important symbols/configuration: all state lives in `MAX77650_REG_CNFG_GPIO`; direction, input value, drive mode, output value, and debounce are single-bit fields; `to_irq()` simply returns the platform IRQ named `"GPI"`.
- Dependencies/integration: platform driver under MAX77650 MFD, using parent regmap and parent I2C client name for labeling.
- Risks/study notes: there is no gpio_irq_chip integration here, only `to_irq()` exposure of a shared IRQ; debounce config only supports enabling the hardware debounce bit, not selecting among durations; one GPIO only, so offset handling is trivial but fixed.
