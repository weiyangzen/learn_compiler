## `sources/bpf-next/drivers/gpio/gpio-max77759.c`
- Purpose: GPIO driver for the Maxim MAX77759 PMIC/MFD child, exposing 2 lines (`GPIO5`, `GPIO6`) and nested GPIO interrupts.
- Important symbols/configuration: `struct max77759_gpio_chip`; MaxQ command wrappers (`*_gpio_trigger_read/write`, `*_gpio_control_read/write`); bitfield macros for trigger, direction, input/output state; `max77759_gpio_irq_chip`; threaded parent IRQ handler `max77759_gpio_irqhandler()`.
- Dependencies/integration: platform child of the MAX77759 MFD; depends on `regmap` for `UIC_INT1*` registers and `max77759_maxq_command()` for indirect GPIO control; registers a `gpio_chip` plus nested IRQ domain through `gpio_irq_chip`.
- Risks/study notes: IRQ type support is edge-only and only rising/falling; IRQ configuration forcibly switches affected lines to input in `max77759_gpio_bus_sync_unlock_helper()`; `get()` explicitly compensates for hardware where input status is invalid for output-configured lines.

## `sources/bpf-next/drivers/gpio/gpio-mb86s7x.c`
- Purpose: Simple 32-line GPIO driver for Fujitsu MB86S7x, with request/free also switching pin mux between GPIO and alternate function.
- Important symbols/configuration: register macros `PDR/DDR/PFR`; `struct mb86s70_gpio_chip`; per-pin operations manipulate one of four 8-bit slices packed into 32-bit registers.
- Dependencies/integration: platform driver with OF and ACPI IDs; MMIO via `devm_platform_ioremap_resource()`; optional clock enable; ACPI interrupt hookup via `acpi_gpiochip_request_interrupts()`.
- Risks/study notes: `to_irq()` linearly scans platform IRQs and matches `irq_get_irq_data(irq)->hwirq`; register values are read as `u32` but stored in `unsigned char`, which works only because each register uses the low 8 bits for the bank.

## `sources/bpf-next/drivers/gpio/gpio-mc33880.c`
- Purpose: SPI GPIO driver for the MC33880 high-side/low-side switch, effectively exposing 8 output-only GPIOs backed by one cached output byte.
- Important symbols/configuration: `struct mc33880`, `port_config` shadow byte, `mc33880_write_config()`, `__mc33880_set()`, `mc33880_set()`.
- Dependencies/integration: SPI driver; requires `struct mc33880_platform_data` with a nonzero `base`; uses `spi_setup()` with `bits_per_word = 8`.
- Risks/study notes: no input support, no direction switching to input, no IRQ support; probe writes the configuration twice by design; comments/macros about pin config appear inherited boilerplate and are unused here.

## `sources/bpf-next/drivers/gpio/gpio-menz127.c`
- Purpose: MCB-bus GPIO driver for MEN 16Z127-family devices, built on `gpio_generic_chip` and extended with debounce and open-drain/push-pull config.
- Important symbols/configuration: MEN register offsets; model IDs `MEN_Z127_ID`, `MEN_Z034_ID`, `MEN_Z037_ID`; `men_z127_debounce()`, `men_z127_set_single_ended()`, `men_z127_set_config()`.
- Dependencies/integration: MCB device memory allocation/release, `devm_ioremap()`, `gpio_generic_chip_init()`, `devm_gpiochip_add_data()`.
- Risks/study notes: debounce math rounds requested microseconds to 50 us hardware units; visible inconsistency: `men_z127_debounce()` has a code path for `debounce == 0` to disable debounce, but the upfront `MEN_Z127_DB_IN_RANGE()` check rejects 0.

## `sources/bpf-next/drivers/gpio/gpio-merrifield.c`
- Purpose: Thin PCI wrapper for Intel Merrifield GPIO, delegating most implementation to the shared Tangier GPIO core.
- Important symbols/configuration: `MRFLD_NGPIO = 192`; large `mrfld_gpio_ranges[]` table mapping GPIO numbers to pinctrl ranges; `mrfld_gpio_get_pinctrl_dev_name()`.
- Dependencies/integration: PCI driver; BAR1 is briefly mapped to read `irq_base` and `gpio_base`, then BAR0 is mapped for the real register block; final registration goes through `devm_tng_gpio_probe()`.
- Risks/study notes: the real logic is in `gpio-tangier.h`/shared code, so this file is mainly topology and resource discovery; pinctrl device name is taken from ACPI `INTC1002` if present, else hardcoded.

## `sources/bpf-next/drivers/gpio/gpio-ml-ioh.c`
- Purpose: PCI GPIO+IRQ driver for ML-IOH hardware, exposing 8 banks with per-bank GPIO chips and generic IRQ chips.
- Important symbols/configuration: `struct ioh_regs` register layout; `num_ports[]` per bank; save/restore helpers for suspend; IRQ mode encoding in `IOH_*`; `ioh_gpio_alloc_generic_chip()`.
- Dependencies/integration: PCI BAR1 MMIO; eight `gpio_chip` instances are allocated in one array and registered with `devm_gpiochip_add_data()`; IRQ descriptors are dynamically allocated per bank and fed into generic irq chips.
- Risks/study notes: parent IRQ handler walks all 8 banks and dispatches per-bank Linux IRQ numbers; suspend/resume assume `drvdata` points at the first element of the bank array and then iterate forward; this driver mixes GPIO and IRQ setup manually rather than using `gpio_irq_chip`.

## `sources/bpf-next/drivers/gpio/gpio-mlxbf.c`
- Purpose: Basic MMIO GPIO driver for first-generation Mellanox BlueField, using the generic GPIO MMIO helper for 54 lines.
- Important symbols/configuration: register offsets for `PIN_STATE`, `PIN_DIR_I/O`, scratchpad, and pad control words; `struct mlxbf_gpio_state` embeds `gpio_generic_chip`.
- Dependencies/integration: platform driver with ACPI match `MLNXBF02`; `gpio_generic_chip_init()` is given 64-bit register width (`sz = 8`) and separate direction input/output registers.
- Risks/study notes: no IRQ support; PM save/restore persists only scratchpad, four pad-control words, and direction registers; `pad_control[MLXBF_GPIO_NR]` stores more entries than this code uses.

## `sources/bpf-next/drivers/gpio/gpio-mlxbf2.c`
- Purpose: BlueField-2 GPIO driver with shared direction-lock resource, optional shared parent IRQ, and generic MMIO GPIO backing.
- Important symbols/configuration: global `yu_arm_gpio_lock` resource and mutex; direction mode registers `YU_GPIO_MODE0/1`; optional per-block `npins`; IRQ registers `CAUSE_*` and immutable `mlxbf2_gpio_irq_chip`.
- Dependencies/integration: platform driver with ACPI match `MLNXBF22`; `gpio_generic_chip_init()` for data set/clear operations; shared parent IRQ requested directly when present.
- Risks/study notes: visible PM bug: `gs->csave_regs` is a pointer but is never allocated before suspend/resume dereference; `direction_output()` ignores its `value` argument and only changes mode bits; `irq_set_type()` only sets requested rise/fall bits and never clears previously enabled ones.

## `sources/bpf-next/drivers/gpio/gpio-mlxbf3.c`
- Purpose: BlueField-3 GPIO driver for two YU blocks, with explicit set/clear MMIO regions and optional shared IRQ handling.
- Important symbols/configuration: separate set/clear/input/cause mappings; `mlxbf3_gpio_irq_chip`; `mlxbf3_gpio_add_pin_ranges()` links GPIO blocks to pinctrl range `"MLNXBF34:00"`.
- Dependencies/integration: platform driver with ACPI match `MLNXBF33`; `gpio_generic_chip_init()` handles data and direction via dedicated MMIO windows; shared parent IRQ is requested directly if available.
- Risks/study notes: `irq_set_type()` accumulates rise/fall enable bits and does not clear stale configuration when changing trigger type; shutdown explicitly disables and clears all interrupts; block identity is inferred from `ngpio` in `add_pin_ranges()`.

## `sources/bpf-next/drivers/gpio/gpio-mm-lantiq.c`
- Purpose: Output-only GPIO driver using Lantiq EBU-backed external latches, presenting 16 GPIOs whose state is mirrored in a shadow word.
- Important symbols/configuration: `struct ltq_mm`, `shadow`, `ltq_mm_apply()` with `ebu_lock`, EBU bus config constants `LTQ_EBU_BUSCON`/`LTQ_EBU_WP`.
- Dependencies/integration: OF platform driver; MMIO region comes from DT and is programmed into EBU address select register; only `direction_output` and `set` are implemented.
- Risks/study notes: initial DT property `lantiq,shadow` is read after `ltq_mm_save_regs()` already pushes the current shadow to hardware, so the DT-provided initial value is stored but not applied during probe.

## `sources/bpf-next/drivers/gpio/gpio-mmio.c`
- Purpose: Core generic implementation for simple memory-mapped GPIO controllers plus an optional generic platform driver (`basic-mmio-gpio`).
- Important symbols/configuration: width-specific read/write accessors; mirrored-bit handling via `be_bits`; cached shadow state `sdata`/`sdir`; `gpio_generic_chip_init()` and config flags such as `GPIO_GENERIC_BIG_ENDIAN`, `GPIO_GENERIC_NO_OUTPUT`, `GPIO_GENERIC_READ_OUTPUT_REG_SET`, `GPIO_GENERIC_UNREADABLE_REG_*`, `GPIO_GENERIC_PINCTRL_BACKEND`.
- Dependencies/integration: heavily reused by many drivers in this subset; optional platform frontend looks up named resources `dat/set/clr/dirout/dirin` and device properties like `label`, `no-output`, `gpio-mmio,base`.
- Risks/study notes: behavior depends strongly on config flags and on whether direction/output registers are readable; shadow caches are authoritative for unreadable hardware; big-endian mirrored `get_multiple()` is supported, but combined “mirrored bits + readable set register” is intentionally not optimized.

## `sources/bpf-next/drivers/gpio/gpio-mockup.c`
- Purpose: software-only GPIO test driver that creates mock GPIO chips, simulated IRQ domains, and debugfs controls for line pull/value behavior.
- Important symbols/configuration: module params `gpio_mockup_ranges` and `gpio_mockup_named_lines`; per-line state in `struct gpio_mockup_line_status`; debugfs files per line; IRQ simulation through `devm_irq_domain_create_sim()`.
- Dependencies/integration: platform driver plus module-init code that registers synthetic platform devices backed by software nodes and properties (`chip-label`, `gpio-base`, `nr-gpios`, optional line names).
- Risks/study notes: debugfs writes change the simulated pull, not necessarily the driven value; IRQ generation is edge-simulated when pull changes on requested input lines; module parameter semantics are nontrivial, especially when a fixed base is provided.

## `sources/bpf-next/drivers/gpio/gpio-moxtet.c`
- Purpose: GPIO expander facade for Turris Mox Moxtet modules, exposing a fixed 12-line layout with some lines hardwired as inputs and others as outputs.
- Important symbols/configuration: `struct moxtet_gpio_desc` with `in_mask`/`out_mask`; currently only `TURRIS_MOX_MODULE_SFP` is described; output lines are offset by `MOXTET_GPIO_INPUTS`.
- Dependencies/integration: `moxtet_driver`; values come from `moxtet_device_read()`, cached output state from `moxtet_device_written()`, and writes from `moxtet_device_write()`.
- Risks/study notes: direction is fixed by module wiring, so unsupported direction changes return `-ENOTSUPP`; unsupported module IDs fail probe; only lines named in the masks are valid, others return `-EINVAL`.

## `sources/bpf-next/drivers/gpio/gpio-mpc5200.c`
- Purpose: Two Freescale MPC52xx GPIO drivers in one file: 8 wakeup GPIOs and 32 simple GPIOs, both using shadow registers plus a global spinlock.
- Important symbols/configuration: `struct mpc52xx_gpiochip`; separate helpers for wakeup vs simple blocks; big-endian register access and reversed bit numbering (`7 - gpio` / `31 - gpio`).
- Dependencies/integration: OF platform drivers `mpc5200-gpio-wkup` and `mpc5200-gpio`; SoC-specific register structs come from `<asm/mpc52xx.h>`.
- Risks/study notes: driver exposes the full hardware-width GPIO spaces even though comments say actual available lines depend on board routing; state writes always go through cached shadows to avoid read/modify/write races.

## `sources/bpf-next/drivers/gpio/gpio-mpc8xxx.c`
- Purpose: GPIO driver for multiple MPC8xxx/QorIQ-compatible blocks, including optional IRQ domain support and several SoC-specific quirks.
- Important symbols/configuration: big-endian mirrored line mapping via `mpc_pin2mask()`; `struct mpc8xxx_gpio_devtype` selects custom `get`, `direction_output`, and IRQ-type handling; optional input-buffer enable via `GPIO_IBE`.
- Dependencies/integration: platform driver with OF and ACPI match; uses `gpio_generic_chip_init()` with big-endian flags; optional linear IRQ domain plus shared parent IRQ cascade.
- Risks/study notes: `mpc8xxx_irq_chip.irq_set_type` is global mutable state overwritten in probe based on matched SoC, which assumes a single controller flavor per system; `remove()` manipulates chained-handler state even though probe uses `devm_request_irq()` for the parent IRQ.

## `sources/bpf-next/drivers/gpio/gpio-mpfs.c`
- Purpose: Regmap-backed GPIO driver for Microchip PolarFire SoC/CoreGPIO blocks, with per-line direction and optional per-line interrupts.
- Important symbols/configuration: per-line control registers `MPFS_GPIO_CTRL(i)`; different input/output register offsets for MPFS vs CoreGPIO via `struct mpfs_gpio_reg_offsets`; interrupt type encodings in bits `[7:5]`.
- Dependencies/integration: platform/OF driver, enabled clock, MMIO regmap with raw-spinlock support; optional multiple parent IRQs are wired into `gpio_irq_chip` with a chained parent handler.
- Risks/study notes: `mpfs_gpio_set()` performs redundant `mpfs_gpio_get()` calls before and after the write; `mpfs_gpio_irq_set_type()` has no default case, so an unsupported `type` can leave `interrupt_type` uninitialized in visible code.

## `sources/bpf-next/drivers/gpio/gpio-mpsse.c`
- Purpose: USB GPIO driver for FTDI MPSSE-capable devices, with 16 GPIOs across two 8-bit banks and polling-based edge IRQ emulation.
- Important symbols/configuration: `struct mpsse_priv`; USB bulk helpers `mpsse_write()`/`mpsse_read()`; bank commands `SET_BITS_CMD`/`GET_BITS_CMD`; quirk table with per-pin names and valid direction masks; worker-based polling in `gpio_mpsse_poll()`.
- Dependencies/integration: USB driver; enters MPSSE mode through vendor control requests; uses `gpio_chip` valid-mask hooks and `gpio_irq_chip` with no hardware parent IRQ.
- Risks/study notes: IRQ support is synthetic and polling-based (`MPSSE_POLL_INTERVAL = 1 ms`), so latency and edge loss are possible; worker lifecycle is complex and synchronized through both mutexes and a raw-spinlocked list; direction/input capability can be per-device constrained by quirks.

## `sources/bpf-next/drivers/gpio/gpio-msc313.c`
- Purpose: GPIO driver for MStar/SigmaStar MSC313-family SoCs where each pin has its own byte register; also bridges a subset of GPIO IRQs into the parent GIC domain.
- Important symbols/configuration: large static name/offset tables (`msc313_data`, `ssd20xd_data`); per-pin bits `MSC313_GPIO_IN/OUT/OEN`; parent IRQ translation only for SPI0-related pins in `msc313e_gpio_child_to_parent_hwirq()`.
- Dependencies/integration: built-in OF platform driver; manually allocates a `gpio_chip`; parent IRQ domain is discovered from the DT interrupt parent and connected via `gpio_irq_chip` parent-domain callbacks.
- Risks/study notes: only SPI0 pins are IRQ-capable in visible code; suspend/resume save only output-enable/output-state bits, not full register bytes; input/output direction uses inverted `OEN` semantics.

## `sources/bpf-next/drivers/gpio/gpio-mt7621.c`
- Purpose: Mediatek MT7621 GPIO driver exposing three 32-bit banks, each as a separate generic GPIO chip with optional shared parent IRQ handling.
- Important symbols/configuration: banked register layout with per-bank stride; per-bank trigger caches `rising/falling/hlevel/llevel`; custom OF xlate maps global GPIO numbers to per-bank chips.
- Dependencies/integration: built-in OF platform driver; each bank is initialized via `gpio_generic_chip_init()`; the same parent IRQ line is requested as shared for each bank.
- Risks/study notes: trigger programming is deferred until IRQ unmask, using cached masks; `mediatek_gpio_irq_type()` clears cached trigger bits then only handles recognized sense types, so unsupported types fall through and return success with no trigger re-enabled in visible code.

## `sources/bpf-next/drivers/gpio/gpio-mvebu.c`
- Purpose: Full-featured Marvell EBU GPIO driver supporting several SoC register layouts, GPIO IRQs, and optional simple PWM/blink functionality on GPIO lines.
- Important symbols/configuration: variant-specific register accessors for Orion/MV78200/Armada XP/A8K; `mvebu_gpio_irq_set_type()` uses input polarity and both-edge emulation; `struct mvebu_pwm` reuses blink counters as PWM outputs.
- Dependencies/integration: OF platform driver; regmap-backed MMIO or syscon-backed register access depending on variant; optional IRQ domain with generic chips; optional PWM chip registration.
- Risks/study notes: both-edge IRQ mode is explicitly race-prone because it flips input polarity after each interrupt; probe ignores the return value of `devm_gpiochip_add_data()` in visible code; suspend/resume preserves both GPIO and PWM state across several SoC-specific mask register layouts.

## `sources/bpf-next/drivers/gpio/gpio-mxc.c`
- Purpose: i.MX GPIO driver covering multiple hardware generations, with generic-chip GPIO access, chained parent IRQs, runtime PM, and some suspend wakeup integration.
- Important symbols/configuration: per-generation `mxc_gpio_hwdata`; legacy 32-line-per-port assumption; both-edge support is native on newer hardware (`EDGE_SEL`) or emulated by flipping high/low trigger state; optional SCU wake configuration on i.MX8.
- Dependencies/integration: OF-only platform driver; generic IRQ chip over a legacy IRQ domain; MX2 uses one shared parent interrupt across all ports via a global list, while MX3-class parts use one parent IRQ per port.
- Risks/study notes: emulated both-edge mode on hardware without `EDGE_SEL` is not true dual-edge and instead alternates level-trigger polarity; runtime suspend disables the chained handler and optionally loses register state on power-off-capable SoCs, so save/restore paths matter.

## `sources/bpf-next/drivers/gpio/gpio-mxs.c`
- Purpose: i.MX23/i.MX28 GPIO driver with one 32-line port per instance, generic GPIO MMIO handling, and per-port chained parent IRQs.
- Important symbols/configuration: SoC-dependent offset macros (`PINCTRL_DOUT/DIN/DOE/...`); `mxs_gpio_set_irq_type()` and `mxs_flip_edge()` implement trigger configuration and both-edge emulation; generic IRQ chip with separate level and edge chip types.
- Dependencies/integration: OF platform driver; all ports share one pinctrl MMIO base, cached in a static `base`; legacy IRQ domain assigns 32 IRQs per port.
- Risks/study notes: both-edge interrupts are emulated by toggling polarity after each event; because the shared MMIO base is static and mapped once, probe/error handling is more global than per-port; registration uses plain `gpiochip_add_data()` rather than a devm helper.
