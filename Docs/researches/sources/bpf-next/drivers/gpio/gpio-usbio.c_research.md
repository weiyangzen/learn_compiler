# Research: sources/bpf-next/drivers/gpio/gpio-usbio.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/gpio/gpio-stp-xway.c`
- Purpose: GPIO driver for Lantiq XWAY STP serial-to-parallel hardware, exposing cascaded shift-register outputs as a `gpio_chip`.
- Important symbols/config: `struct xway_stp`, STP register macros, `xway_stp_hw_init()`, DT properties `lantiq,shadow`, `lantiq,groups`, `lantiq,dsl`, `lantiq,phy{1..4}`, `lantiq,rising`. `groups` controls `ngpio` via `fls(groups) * 8`.
- Dependencies/integration: platform driver with OF match `lantiq,gpio-stp-xway`, clock enable via `devm_clk_get_enabled()`, SoC-specific behavior gated by `of_machine_is_compatible()`.
- Risks/study notes: hardware-owned DSL/PHY bits are masked out through `reserved`; `get()` reads hardware register state rather than `shadow`; software update (`XWAY_STP_CON_SWU`) is only triggered when no hardware-reserved bits are present.

## `sources/bpf-next/drivers/gpio/gpio-syscon.c`
- Purpose: generic syscon/regmap-backed GPIO driver for small GPIO blocks embedded in system controller registers.
- Important symbols/config: `struct syscon_gpio_data` describes per-compatible bit layout and capabilities; compatible-specific configs include CLPS711X, Keystone DSP, and RK3328 mute GPIO.
- Dependencies/integration: relies on `regmap`, `syscon_regmap_lookup_by_phandle()` / parent syscon fallback, and `gpio,syscon-dev` phandle cells for data/direction register bit offsets.
- Risks/study notes: `direction_input()` / `direction_output()` do not propagate `regmap_update_bits()` failures for direction changes; probe logs missing offsets but may continue with zeroed offsets if properties are absent.

## `sources/bpf-next/drivers/gpio/gpio-tangier.c`
- Purpose: reusable Intel Tangier GPIO core providing MMIO GPIO, IRQ, debounce, pin-range, and suspend/resume support.
- Important symbols/config: register helpers `gpio_reg*()`, `struct tng_gpio_context`, `tng_irqchip`, exported `devm_tng_gpio_probe()`, debounce via `GFBR`, level/edge selection via `GITR` and `GLPR`.
- Dependencies/integration: expects a pre-filled `struct tng_gpio` from platform-specific code, integrates with gpiolib IRQ domains, pinctrl generic config, and PM via exported `tng_gpio_pm_ops`.
- Risks/study notes: output value and direction are written in separate steps, so direction switching is not one locked transaction; resume restores saved levels through `GPSR`, which is worth checking carefully for low-output restoration semantics.

## `sources/bpf-next/drivers/gpio/gpio-tangier.h`
- Purpose: shared Tangier GPIO header defining the platform data contract used by `gpio-tangier.c` and its users.
- Important symbols/config: `struct tng_wake_regs`, `struct tng_gpio_pinrange`, `GPIO_PINRANGE()`, `struct tng_gpio_pin_info`, `struct tng_gpio_info`, `struct tng_gpio`, wake-register constants for EHL and MRFLD.
- Dependencies/integration: consumed by platform-specific Tangier GPIO drivers that populate register bases, IRQ number, wake register layout, pin ranges, and controller sizing.
- Risks/study notes: this header is effectively the ABI between the generic core and SoC glue; wrong pin-range or wake-register data will miswire GPIO numbering or wake handling.

## `sources/bpf-next/drivers/gpio/gpio-tb10x.c`
- Purpose: Abilis TB10X GPIO driver built on `gpio_generic_chip`, with optional interrupt-controller support.
- Important symbols/config: `struct tb10x_gpio`, fixed register offsets, `gpio_generic_chip_init()` config, linear IRQ domain plus generic IRQ chip setup when `interrupt-controller` is present.
- Dependencies/integration: requires DT `abilis,ngpio`; optional IRQ cascade uses `platform_get_irq()`, `irq_domain_create_linear()`, and generic-chip helpers.
- Risks/study notes: IRQ type support is restricted to both-edge only; remove path manually tears down generic-chip/domain state, so lifetime handling is more brittle than newer fully-devm IRQ setups.

## `sources/bpf-next/drivers/gpio/gpio-tc3589x.c`
- Purpose: GPIO and nested IRQ driver for the Toshiba TC3589x MFD GPIO block.
- Important symbols/config: `template_chip`, per-bank cached interrupt-control arrays `regs`/`oldregs`, threaded parent IRQ handler `tc3589x_gpio_irq()`, pin config support for open-drain/open-source/push-pull.
- Dependencies/integration: depends on parent `struct tc3589x` MFD accessors (`reg_read`, `reg_write`, `block_read`, `set_bits`) and a platform IRQ.
- Risks/study notes: IRQ register writes in `irq_sync_unlock()` ignore write errors; cache sizes are fixed at 3 banks, so the visible implementation assumes a maximum 24 GPIO lines.

## `sources/bpf-next/drivers/gpio/gpio-tegra.c`
- Purpose: legacy NVIDIA Tegra GPIO controller driver with GPIO, chained IRQ, debounce, PM save/restore, and PMC parent-domain integration.
- Important symbols/config: `struct tegra_gpio_info`, `struct tegra_gpio_bank`, SoC config tables for Tegra20/30/210, masked upper-register write scheme, two IRQ chip variants (`tegra_gpio_irq_chip`, `tegra210_gpio_irq_chip`).
- Dependencies/integration: uses pinctrl request/direction helpers, per-bank parent IRQs from platform resources, optional PMC parent domain discovery, debugfs, and PM ops.
- Risks/study notes: bank/port/bit math and SoC-specific strides are central to correctness; suspend switches interrupt enables to `wake_enb`, so wake bookkeeping is part of functional behavior, not just PM metadata.

## `sources/bpf-next/drivers/gpio/gpio-tegra186.c`
- Purpose: newer Tegra GPIO family driver for Tegra186+ with per-pin register windows, security/VM filtering, hierarchical IRQs, pin ranges, and optional hardware timestamping.
- Important symbols/config: `struct tegra_gpio_soc`, `struct tegra_gpio_port`, `tegra186_gpio_get_base()`, `tegra186_gpio_is_accessible()`, `init_valid_mask`, route mapping, many SoC port tables and OF/ACPI match entries.
- Dependencies/integration: integrates with DT/ACPI, parent wakeup/PMC IRQ domains, optional HTE timestamps, and pinctrl group-range registration through compatible pinmux nodes.
- Risks/study notes: inaccessible pins are filtered via security/VM registers rather than removed from the controller description; route mapping currently collapses multi-IRQ-per-bank hardware to one parent IRQ per bank for simplicity.

## `sources/bpf-next/drivers/gpio/gpio-thunderx.c`
- Purpose: Cavium ThunderX/OCTEON-TX PCI GPIO driver with per-line MSI-X backed IRQs.
- Important symbols/config: `struct thunderx_gpio`, `struct thunderx_line`, `bit_cfg_reg()`, `intr_reg()`, `invert_mask`/`od_mask`, `GLITCH_FILTER_400NS`, hierarchical GPIO IRQ chip mapped to MSI parent domain.
- Dependencies/integration: PCI BAR0 MMIO, `pci_enable_msix_range()` for one MSI-X vector per line, gpiolib IRQ-domain push/pop to associate child GPIO IRQs with parent MSI IRQs.
- Risks/study notes: open-drain mode is hardware-quirky and mirrored in software using inversion plus OD masks; non-GPIO muxed pins are only rejected at request/use time, not hidden from the line count.

## `sources/bpf-next/drivers/gpio/gpio-timberdale.c`
- Purpose: Timberdale FPGA GPIO driver with simple register GPIO operations and legacy chained IRQ support.
- Important symbols/config: `struct timbgpio`, `timbgpio_update_bit()`, `last_ier` shadow, hardcoded register map, per-line IRQ installation with `irq_set_chip_and_handler()`.
- Dependencies/integration: relies on platform data for pin count, base numbering, and IRQ base; optional parent IRQ drives a manual interrupt fanout.
- Risks/study notes: interrupt handling is legacy and depends on preallocated Linux IRQ numbers; `last_ier` exists specifically to work around hardware versions that corrupt the interrupt-enable register on concurrent interrupts.

## `sources/bpf-next/drivers/gpio/gpio-tn48m.c`
- Purpose: minimal Delta TN48M CPLD GPIO driver using the generic `gpio-regmap` helper.
- Important symbols/config: `struct tn48m_gpio_config`, two compatibles (`delta,tn48m-gpo` and `delta,tn48m-gpi`), per-instance `reg` property selects register base.
- Dependencies/integration: requires a parent regmap and registers either `reg_set_base` or `reg_dat_base` depending on directionality.
- Risks/study notes: instances are tiny and one-directional; failure to provide a parent regmap or the `reg` property aborts probe immediately.

## `sources/bpf-next/drivers/gpio/gpio-tpic2810.c`
- Purpose: GPIO facade over the TI TPIC2810 I2C LED/output driver.
- Important symbols/config: `struct tpic2810`, single cached `buffer`, write command `TPIC2810_WS_COMMAND`, output-only template chip with `set_multiple`.
- Dependencies/integration: pure I2C SMBus byte-data writes, OF and I2C ID matching, mutex protects read-modify-write of the cached byte.
- Risks/study notes: `set()` and `set_multiple()` always return success even if the SMBus write fails, because `tpic2810_set_mask_bits()` swallows the error.

## `sources/bpf-next/drivers/gpio/gpio-tps65086.c`
- Purpose: output-only GPIO driver for four TPS65086 PMIC GPO lines.
- Important symbols/config: `struct tps65086_gpio`, register `TPS65086_GPOCTRL`, line bits are `BIT(4 + offset)`, output-only template chip.
- Dependencies/integration: child platform driver layered on parent `struct tps65086` regmap from the MFD core.
- Risks/study notes: functionality is intentionally minimal: no input path, no pin config, and `direction_output()` is just an initial-value write into the same register used by `set()`.

## `sources/bpf-next/drivers/gpio/gpio-tps65218.c`
- Purpose: 3-line GPO driver for TPS65218 with PMIC-specific request-time setup and per-pin drive-mode policy.
- Important symbols/config: `request()` reconfigures sequencer and mux bits per offset, `set_config()` supports only the open-drain/push-pull cases allowed by hardware wiring.
- Dependencies/integration: uses parent TPS65218 helpers `tps65218_set_bits()` / `tps65218_clear_bits()` with protection level `TPS65218_PROTECT_L1`.
- Risks/study notes: important side effects happen in `request()`, not probe; callers that bypass normal request ownership assumptions may miss required PMIC reconfiguration.

## `sources/bpf-next/drivers/gpio/gpio-tps65219.c`
- Purpose: GPIO/GPO driver for TPS65214 and TPS65219-family PMICs, with one special bidirectional GPIO0 and additional output-only GPOs.
- Important symbols/config: separate template chips for TPS65214 vs TPS65219, `change_dir` callback indirection, special handling of GPIO0 direction via `GENERAL_CONFIG` or `MFP_1_CONFIG`.
- Dependencies/integration: parent `struct tps65219` regmap plus platform ID table choosing the PMIC model.
- Risks/study notes: `get()`, `direction_input()`, and `direction_output()` call `tps65219_gpio_get_direction()` unconditionally, which looks wrong for the TPS65214 path that has its own direction accessor; comment mentions TPS65215, but no platform ID for it is visible here.

## `sources/bpf-next/drivers/gpio/gpio-tps6586x.c`
- Purpose: simple TPS6586x PMIC GPIO driver with output support and IRQ mapping helper.
- Important symbols/config: `TPS6586X_GPIOSET1/2`, `direction_output()` programs mode bits in `GPIOSET1`, `to_irq()` maps PMIC interrupt sources `TPS6586X_INT_PLDO_0 + offset`.
- Dependencies/integration: depends on parent TPS6586x MFD accessors and optional platform `gpio_base`.
- Risks/study notes: code explicitly notes missing dedicated-input handling; API surface includes `get()` and `to_irq()`, but no input direction path is implemented.

## `sources/bpf-next/drivers/gpio/gpio-tps65910.c`
- Purpose: TPS65910/TPS65911 GPIO driver with optional DT-configured sleep behavior.
- Important symbols/config: chip-specific `ngpio` selection, per-line register `TPS65910_GPIO0 + offset`, DT parser for `ti,en-gpio-sleep`, optional base from platform data.
- Dependencies/integration: child platform driver over parent TPS65910 MFD regmap and optional OF node.
- Risks/study notes: `tps65910_gpio_get()` does not check the `regmap_read()` return before using `val`; sleep-bit initialization is best-effort and only warns on failures.

## `sources/bpf-next/drivers/gpio/gpio-tps65912.c`
- Purpose: bidirectional GPIO driver for five TPS65912 PMIC lines.
- Important symbols/config: `get_direction`, `direction_input`, `direction_output`, `get`, and `set` all manipulate `TPS65912_GPIO1 + offset` register bits (`GPIO_CFG_MASK`, `GPIO_SET_MASK`, `GPIO_STS_MASK`).
- Dependencies/integration: parent `struct tps65912` regmap from the PMIC MFD.
- Risks/study notes: deliberately thin wrapper with no IRQ or extra pin configuration; correctness depends entirely on the parent MFD register definitions and access ordering.

## `sources/bpf-next/drivers/gpio/gpio-tps68470.c`
- Purpose: GPIO driver for TPS68470 PMIC, covering 7 regular GPIOs plus 3 fixed logic outputs.
- Important symbols/config: split between `GPDO` and `SGPO`, per-regular-pin mode register `TPS68470_GPIO_CTL_REG_A(offset)`, named lines array, optional `daisy-chain-enable` property.
- Dependencies/integration: uses parent regmap from the MFD and registers as a platform child.
- Risks/study notes: probe-time `daisy-chain-enable` forces GPIO1 and GPIO2 into input mode; error logging in `get()` reports `TPS68470_REG_SGPO` even when the failing read may have been from `GPDO`.

## `sources/bpf-next/drivers/gpio/gpio-tqmx86.c`
- Purpose: TQMx86 PLD GPIO driver with 4 outputs, 4 inputs, chained IRQ support, and software-emulated both-edge interrupts.
- Important symbols/config: fixed register map, `irq_type[]` stores trigger mode plus masked/unmasked state, `tqmx86_gpio_irq_config()` rewrites per-input trigger encoding in `GPIIC`.
- Dependencies/integration: I/O-port mapped platform device, optional parent IRQ, runtime PM enabled so the IRQ subsystem can hold a PM reference on the irqdomain.
- Risks/study notes: only GPIOs 4-7 are IRQ-capable; both-edge support depends on re-reading input state and flipping the programmed edge after each interrupt.

## `sources/bpf-next/drivers/gpio/gpio-ts4800.c`
- Purpose: very small TS-4800 FPGA GPIO driver built entirely on `gpio_generic_chip`.
- Important symbols/config: 16-bit input/output/direction register offsets, `gpio_generic_chip_init()` with `sz = 2`.
- Dependencies/integration: single MMIO resource, no custom IRQ or pin policy, devm registration.
- Risks/study notes: no local per-line logic or overrides are visible; behavior is almost entirely delegated to the generic GPIO helper configuration.

## `sources/bpf-next/drivers/gpio/gpio-ts4900.c`
- Purpose: I2C/regmap GPIO driver for Technologic Systems FPGA-core GPIO blocks.
- Important symbols/config: per-pin register bits `TS4900_GPIO_OE`, `OUT`, and compatible-selected input bit (`TS4900_GPIO_IN` or `TS7970_GPIO_IN`), glitch-avoidance ordering in direction transitions.
- Dependencies/integration: I2C regmap with 16-bit register addresses, optional `ngpios` property, OF compatible selects board input semantics.
- Risks/study notes: several `regmap_read()` calls ignore the return value before using `reg`; output direction changes rely on specific register layout to avoid line glitches.

## `sources/bpf-next/drivers/gpio/gpio-ts5500.c`
- Purpose: legacy Technologic Systems TS-5500/TS-5600 DIO block driver using raw I/O ports and static per-block pin maps.
- Important symbols/config: `struct ts5500_dio` tables describe value/control ports, direction capability, and optional hardwired IRQ for each line; supported blocks are DIO1, DIO2, and LCD-as-DIO.
- Dependencies/integration: platform ID chooses the pin table, raw `inb()/outb()` access, platform IRQ resource used only for the one IRQ-capable input per block.
- Risks/study notes: shared port `0x7d` is tracked through global `hex7d_reserved`, so multi-instance behavior depends on probe order; IRQ support is intentionally narrow and hardware-specific.

## `sources/bpf-next/drivers/gpio/gpio-twl4030.c`
- Purpose: GPIO subchip driver for TWL4030/TPS659x0 PMICs, optionally exposing two LED outputs as extra GPIOs.
- Important symbols/config: on-demand power control in `twl_request()` / `twl_free()`, LED control through `cached_leden`, DT-derived pullup/pulldown/debounce/MMC-CD settings, optional OMAP3 WLAN-power hog/export quirk.
- Dependencies/integration: heavy use of TWL I2C/MFD helpers, legacy IRQ descriptor allocation plus `twl4030_sih_setup()`, OF match `ti,twl4030-gpio`.
- Risks/study notes: behavior differs for built-in vs module builds because IRQ dispatch is disabled when `is_module()` is true; this file mixes normal GPIO semantics with LED-open-drain semantics in one gpiochip.

## `sources/bpf-next/drivers/gpio/gpio-twl6040.c`
- Purpose: GPO-only driver for the TWL6040/TWL6041 audio companion chip.
- Important symbols/config: single register `TWL6040_REG_GPOCTL`, fixed output direction, number of GPOs chosen from chip revision at probe time.
- Dependencies/integration: parent TWL6040 MFD accessors and revision query.
- Risks/study notes: the file mutates a global static `twl6040gpo_chip` during probe (`base`, `ngpio`, `parent`), so multiple concurrent instances would share template state.

## `sources/bpf-next/drivers/gpio/gpio-uniphier.c`
- Purpose: Socionext UniPhier GPIO driver with banked MMIO GPIO, separate hierarchical IRQ domain, and suspend/resume state save.
- Important symbols/config: bank/register translation helpers, IRQ control registers at `0x90`-`0x9c`, custom IRQ-domain ops using `socionext,interrupt-ranges`, both-edge IRQ support via IRQ mode plus filter enable.
- Dependencies/integration: parent IRQ domain discovered from OF, generic request/free, PM sleep ops, DT property `ngpios`.
- Risks/study notes: only offsets at or above `UNIPHIER_GPIO_IRQ_OFFSET` can map to IRQs; both-edge detection depends on the shared controller-wide noise filter, so debounce-like behavior is not per-pin configurable.

## `sources/bpf-next/drivers/gpio/gpio-vf610.c`
- Purpose: Freescale/NXP VF610/i.MX ULP GPIO driver combining `gpio_generic_chip` data access with separate PORT-based IRQ control.
- Important symbols/config: `struct fsl_gpio_soc_data` selects layout differences (`have_paddr`, `have_dual_base`), per-pin cached IRQ type in `irqc[]`, chained handler reads `PORT_ISFR`, generic-chip backend uses `GPIO_PDIR/PDOR/PDDR`.
- Dependencies/integration: OF match data for VF610, i.MX7ULP, and i.MX8ULP families, optional `port` and `gpio` clocks, parent IRQ, pinctrl backend flags through `gpio_generic_chip_init()`.
- Risks/study notes: legacy-compatible dual-base fallback logic for some compatibles is subtle; IRQ enable/unmask rewrites the full PCR interrupt config from cached `irqc[]`, so a missing or stale type leaves the line disabled or misprogrammed.
