## `sources/bpf-next/drivers/message/fusion/mptspi.c`
- Purpose: PCI/SCSI host driver for LSI Fusion MPT SPI adapters; bridges MPT firmware messaging to the Linux SCSI SPI transport and device-discovery path.
- Important symbols: `mpt_saf_te` module param toggles forced SAF-TE handling; `mptspi_setTargetNegoParms()` derives width/sync/QAS/IU negotiation from inquiry data, adapter limits, and NVRAM; `mptspi_read_spi_device_pg0()` / `mptspi_write_spi_device_pg1()` read and write firmware SCSI device config pages; `mptspi_qcmd()` gates command submission; `mptspi_probe()` wires the `scsi_host_template`, transport template, message contexts, and optional RAID bus-reset flow.
- Dependencies: Linux SCSI core and SPI transport (`scsi_transport_spi.h`), MPT core/helpers from `mptbase.h` and `mptscsih.h`, PCI, DMA-coherent config-page buffers, workqueues, and MPT event/reset registration.
- Integration role: owns target/lun private objects (`VirtTarget`, `VirtDevice`), maps RAID volumes and RAID components onto SCSI channels, performs domain validation and renegotiation, and exposes transport attributes (`period`, `offset`, `width`, `iu`, `dt`, `qas`, etc.) via `spi_function_template`.
- Risks: negotiation state is partly global (`ioc->spi_data.noQas`) so one mixed-capability device can suppress QAS more broadly; `mptspi_read_parameters()` ignores the return value from `mptspi_read_spi_device_pg0()` and then consumes the buffer; several paths rely on firmware page lengths and adapter state being sane; delayed work revalidates devices after RAID/reset events and depends on stable `hostdata`.
- Study notes: channel `1` is a synthetic RAID-component channel; `mptscsih_quiesce_raid()` brackets DV on RAID members; `mptspi_deny_binding()` blocks SPI transport binding for RAID virtual volumes on channel `0`; IOC reset and resume both trigger renegotiation work.

## `sources/bpf-next/drivers/mfd/88pm800.c`
- Purpose: MFD parent driver for the Marvell 88PM800 PMIC; sets up auxiliary I2C pages, IRQ decoding, GPADC defaults, and child devices for RTC, onkey, and regulators.
- Important symbols: register/bit definitions for four interrupt status/mask banks; `pm800_irqs` and `pm800_irq_chip` describe regmap-IRQ layout; `pm800_pages_init()` creates dummy I2C clients for the power and GPADC pages; `device_gpadc_init()` enables measurement FSM and biasing; `device_800_init()` sequences wakeup-state read, GPADC, IRQ, then child registration.
- Dependencies: shared `pm80x_init()`/`pm80x_deinit()` core, `regmap_i2c`, `regmap_irq`, `mfd_add_devices()`, platform data for RTC and battery-detect behavior.
- Integration role: provides the root `pm80x_chip`, attaches extra page regmaps under `chip->subchip`, and instantiates named subdevices `88pm80x-onkey`, `88pm80x-rtc`, and `88pm80x-regulator`.
- Risks: error unwinding in `device_800_init()` is uneven; failure after `device_onkey_init()` but before full completion can skip `mfd_remove_devices()`/IRQ teardown on some branches; static `rtc_devs` is mutated with platform data, so probe-time state is shared globally.
- Study notes: the probe assigns page addresses as `client->addr + 1` and `+ 2`; RTC alarm-wakeup state is sampled before IRQ init because IRQ setup may clear the relevant latch.

## `sources/bpf-next/drivers/mfd/88pm805.c`
- Purpose: MFD parent for the Marvell 88PM805 companion/audio PMIC; mostly IRQ setup plus registration of a codec child device.
- Important symbols: `pm805_irqs` regmap-IRQ table over two interrupt registers; `device_irq_init_805()` configures interrupt clear mode on `PM805_INT_STATUS0` and delays for the 32K clock domain; `codec_resources` exports IRQs for mic detect and headphone short events; `device_805_init()` binds the codec child.
- Dependencies: shared `pm80x_init()`/`pm80x_deinit()` core, `regmap_irq`, `mfd_add_devices()`, platform `plat_config` callback.
- Integration role: creates the `88pm80x-codec` subdevice and translates PM805 interrupt bits into child IRQ resources.
- Risks: `pm805_probe()` always falls through the `err_805_init:` label and calls `pm80x_deinit()` even after successful `device_805_init()`, so probe success still tears down shared core state; the IRQ enum-to-mask mapping is non-obvious and worth cross-checking against hardware docs because names and masks are not in straightforward order.
- Study notes: unlike `88pm800.c`, there are no extra page clients; this file assumes the base `pm80x_chip` already owns the primary regmap and IRQ line.

## `sources/bpf-next/drivers/mfd/88pm80x.c`
- Purpose: small shared core for Marvell 88PM80x-family I2C devices; allocates `pm80x_chip`, creates the base regmap, identifies the chip, and links PM800/PM805 companion instances.
- Important symbols: `PM80X_CHIP_ID` decoding macros; `chip_mapping[]` maps chip-id fields to `CHIP_PM800`, `CHIP_PM805`, `CHIP_PM860`; exported `pm80x_regmap_config`; `pm80x_init()` and `pm80x_deinit()` implement lifecycle; `pm80x_pm_ops` toggles IRQ wake based on `wu_flag`.
- Dependencies: `regmap_i2c`, I2C client data, exported symbols consumed by `88pm800.c` and `88pm805.c`.
- Integration role: centralizes chip detection and the temporary PM800/PM805 companion linkage via the global `g_pm80x_chip`.
- Risks: the companion workaround is global and unprotected, so it assumes a very small, ordered probe/remove set; `pm80x_deinit()` dereferences `g_pm80x_chip` without a null check; the workaround couples unrelated device instances if multiple families are present.
- Study notes: chip type comes from the high three bits of register `0x00`; the “companion” relation is explicitly documented as a hardware workaround rather than a clean design.

## `sources/bpf-next/drivers/mfd/88pm860x-core.c`
- Purpose: main MFD/IRQ core for Marvell 88PM8606/8607 devices; manages nested IRQs, companion-device pairing, and a large set of child blocks (regulators, backlights, LEDs, RTC, touch, charger, codec, etc.).
- Important symbols: large `resource`/`mfd_cell` tables describe register slices and IRQ resources; `pm860x_irqs[]` plus `pm860x_irq_chip` implement custom nested interrupt control; `device_irq_init()` creates a legacy IRQ domain and threaded parent IRQ; `pm8606_osc_enable()` / `pm8606_osc_disable()` export oscillator voting; `pm860x_probe()` optionally parses DT and creates a dummy companion I2C client.
- Dependencies: raw helper functions from `88pm860x-i2c.c`, `irq_domain`, `mfd_add_devices()`, platform data and DT properties, regulator and charger-manager data structures.
- Integration role: this is the family root; it distinguishes PM8606 vs PM8607 by I2C address, may bind both through one probe, and fans out device-specific children based on chip role.
- Risks: `pm860x_irq_sync_unlock()` uses a static `cached[3]` mask array shared across all chip instances; many child-init helpers log and continue on failures, so probe can succeed with partial functionality; `irq_domain_create_legacy()` return value is not stored or checked.
- Study notes: the companion model is central here too, but unlike `88pm80x.c` it creates explicit dummy I2C devices; `pm860x_dt_init()` only reads IRQ clear mode and companion address, so other configuration still depends on platform data.

## `sources/bpf-next/drivers/mfd/88pm860x-i2c.c`
- Purpose: low-level register access layer for PM860x devices, including normal regmap-backed reads/writes and special paged-access sequences that bypass regmap.
- Important symbols: exported wrappers `pm860x_reg_read()`, `pm860x_reg_write()`, `pm860x_bulk_read()`, `pm860x_bulk_write()`, `pm860x_set_bits()` choose main vs companion regmap from the `i2c_client`; `pm860x_page_reg_write()` and `pm860x_page_bulk_read()` perform magic register sequences around raw I2C transfers.
- Dependencies: `pm860x_chip` clientdata, `regmap`, and direct access to `i2c_adapter->algo->master_xfer`.
- Integration role: shared utility layer used by `88pm860x-core.c` and likely child drivers needing special page access.
- Risks: `write_device()` uses a fixed `unsigned char buf[2]` but copies `bytes` bytes into `&buf[1]`, so calls with `bytes > 1` would overflow; raw transfer helpers bypass regmap caching/locking and assume adapter `master_xfer` availability.
- Study notes: page access is serialized with `i2c_lock_bus(..., I2C_LOCK_SEGMENT)` and uses reads from `0xFA/0xFB/0xFF` to enter the page window, then `0xFE/0xFC` to exit.

## `sources/bpf-next/drivers/mfd/88pm886.c`
- Purpose: modern regmap-based MFD core for the Marvell 88PM886 PMIC.
- Important symbols: `pm886_regmap_config` caps register space at `PM886_REG_RTC_SPARE6`; `pm886_regmap_irq_chip` exposes an onkey interrupt; `pm886_devs[]` creates `gpadc`, `onkey`, `regulator`, and `rtc` children; `pm886_power_off_handler()` sets `PM886_SW_PDOWN`; `pm886_setup_irq()` switches to write-clear interrupt mode and installs the regmap IRQ chip.
- Dependencies: I2C, OF match data for expected chip ID, `regmap_i2c`, `regmap_irq`, `devm_mfd_add_devices()`, system power-off handler support.
- Integration role: compact parent driver that validates hardware ID, publishes a regmap IRQ domain to children, and optionally marks the device as a wakeup source.
- Risks: only one IRQ is described even though the IRQ chip spans four status registers; the driver strictly rejects mismatched chip IDs from DT match data, so bindings and silicon revision data must stay aligned.
- Study notes: unlike older Marvell PMIC cores here, everything is `devm_` managed and there is no separate remove path.

## `sources/bpf-next/drivers/mfd/Kconfig`
- Purpose: build-time menu for MFD drivers; in this subset it defines the selectable configuration symbols for Marvell PMIC/MFD support and the shared `MFD_CORE`.
- Important symbols/configuration: `MFD_CORE` is a tristate that selects `IRQ_DOMAIN`; `MFD_88PM800` and `MFD_88PM805` are tristates depending on `I2C` and selecting `REGMAP_I2C`, `REGMAP_IRQ`, and `MFD_CORE`; `MFD_88PM860X` is a `bool` depending on `I2C=y`; `MFD_88PM886_PMIC` is a `bool` depending on `I2C=y` and `OF`.
- Dependencies: each Marvell symbol wires in core kernel subsystems (`REGMAP_I2C`, `REGMAP_IRQ`, `MFD_CORE`) and constrains whether the driver may be modular.
- Integration role: determines which objects from `drivers/mfd/Makefile` are built and whether they are built-in or loadable modules.
- Risks: `MFD_88PM860X` and `MFD_88PM886_PMIC` being `bool` force built-in usage and exclude module deployment; `MFD_CORE` defaults to `n` and relies on selection by leaf drivers.
- Study notes: the help text consistently frames these as core APIs only, with functional child drivers enabled elsewhere.

## `sources/bpf-next/drivers/mfd/Makefile`
- Purpose: object composition for MFD drivers.
- Important symbols/configuration: `88pm860x-objs := 88pm860x-core.o 88pm860x-i2c.o` builds PM860x as a multi-object module; `obj-$(CONFIG_MFD_88PM800) += 88pm800.o 88pm80x.o` and `obj-$(CONFIG_MFD_88PM805) += 88pm805.o 88pm80x.o` share the common `88pm80x.o`; `obj-$(CONFIG_MFD_88PM886_PMIC) += 88pm886.o`; generic infrastructure is enabled with `obj-$(CONFIG_MFD_CORE) += mfd-core.o`.
- Dependencies: mirrors the Kconfig symbols and exposes which helpers are linked directly into each logical driver.
- Integration role: shows that PM800/PM805 each get their own top-level object plus the shared 88PM80x helper, while PM860x is a single composed object.
- Risks: shared helper objects such as `88pm80x.o` and `abx500-core.o` mean bugs in common code propagate across multiple drivers.
- Study notes: for this subset, build composition explains the split between family-specific core files and generic low-level helpers.

## `sources/bpf-next/drivers/mfd/aat2870-core.c`
- Purpose: MFD core for the AnalogicTech AAT2870, exposing backlight and four LDO regulators with a small software register cache.
- Important symbols: `aat2870_regs[]` defines register readability/writeability and reset defaults; `aat2870_read()` / `write()` / `update()` wrap raw I2C access under `io_lock`; `aat2870_enable()` / `disable()` drive an optional enable GPIO; `aat2870_devs[]` describes one backlight and four regulator children; suspend/resume fully power-cycle and restore cached writable registers.
- Dependencies: I2C byte transfers, GPIO, `mfd_add_devices()`, platform data for subdevice payloads and optional board init/uninit hooks, debugfs when enabled.
- Integration role: root driver that owns the device-wide cache and shares function pointers with children through `struct aat2870_data`.
- Risks: `aat2870->reg_cache = aat2870_regs` points all instances at one mutable global cache, so multiple devices would share cached values; `aat2870_i2c_probe()` dereferences `pdata` without a null check; `aat2870_reg_write_file()` does not advance past the parsed address before parsing the value, so debugfs writes likely reread the address token.
- Study notes: registers marked unreadable are served entirely from cache; debugfs dumping respects readable vs cached-only semantics.

## `sources/bpf-next/drivers/mfd/ab8500-core.c`
- Purpose: central MFD/IRQ core for the ST-Ericsson AB8500 family (AB8500/8505/9540/8540), accessed through PRCMU-backed register operations.
- Important symbols: `ab8500_prcmu_read()` / `write()` / `write_masked()` provide the transport; `ab8500_ops` is registered into the ABX500 helper layer; `ab8500_irq_chip`, `ab8500_hierarchical_irq()`, and related latch helpers implement nested interrupt dispatch; version-specific `mfd_cell` arrays choose children per silicon family; sysfs attributes expose chip ID, switch-off, turn-on, and `dbbrstn` state.
- Dependencies: PRCMU ABB accessors, `abx500-core`, IRQ domains, `mfd_add_devices()`, platform IRQ resources, device-tree compatible strings for child matching.
- Integration role: this file is the parent for most AB8500-family function drivers, translating register I/O and latch/mask IRQ hardware into common Linux abstractions.
- Risks: global override state (`turn_on_stat_mask` / `turn_on_stat_set`) is process-wide; error handling after some `mfd_add_devices()` calls and sysfs group creation can leave partial state; `ab8500_irq_set_type()` ignores the requested type even though GPIO rising/falling sharing is encoded in masking logic.
- Study notes: interrupt-register layout differs significantly by chip revision; early AB8500 silicon lacks some interrupt registers; AB9540 has a charger-detect workaround that rewrites the interpreted turn-on reason.

## `sources/bpf-next/drivers/mfd/ab8500-sysctrl.c`
- Purpose: system-control child driver for AB8500, providing exported sysctrl register accessors and the platform power-off implementation.
- Important symbols: global `sysctrl_dev`; `ab8500_power_off()` optionally reboots into `"charging"` if charger plus known battery are present, otherwise sets `AB8500_STW4500CTRL1_SWOFF`; `ab8500_sysctrl_read()` / `ab8500_sysctrl_write()` are exported wrappers over ABX500 register helpers.
- Dependencies: ABX500 register API, power-supply class (`ab8500_ac`, `ab8500_usb`, `ab8500_btemp`), `machine_restart()`, legacy `pm_power_off`.
- Integration role: binds as an MFD child and becomes the system-wide power-off backend for AB8500 platforms.
- Risks: single global `sysctrl_dev` and global `pm_power_off` mean only one active instance is really supported; charger detection relies on hard-coded power-supply names; the shutdown path blocks signals and performs low-level register writes late in system teardown.
- Study notes: only SYS_CTRL1 and SYS_CTRL2 banks are accepted; missing parent binding surfaces as `-EPROBE_DEFER`.

## `sources/bpf-next/drivers/mfd/abx500-core.c`
- Purpose: tiny dispatch layer for ABX500-family children, storing per-parent register-access ops and forwarding helper calls.
- Important symbols: global `abx500_list`; `abx500_register_ops()` stores an `abx500_ops` copy per parent device; `abx500_set/get/mask_and_set_register_interruptible()` and related helpers resolve the parent by `dev->parent` and call the registered hooks.
- Dependencies: linked-list infrastructure and exported symbols consumed by AB8500-family subdrivers.
- Integration role: separates family-independent children from the actual transport/parent implementation, letting children call a common ABI.
- Risks: the global list is not protected by any lock, so registration, removal, and lookups are concurrency-sensitive; removal only unlinks the node and depends on devm lifetime for memory cleanup.
- Study notes: lookup is by exact device pointer identity, not by bus address or type; unsupported operations return `-ENOTSUPP`.

## `sources/bpf-next/drivers/mfd/ac100.c`
- Purpose: MFD core for the X-Powers AC100 audio codec/RTC device on the Allwinner RSB bus.
- Important symbols: `ac100_regmap_config` uses 8-bit register addresses and 16-bit values with explicit writable/volatile tables and `REGCACHE_MAPLE`; `ac100_cells[]` splits the device into `ac100-codec` and `ac100-rtc`; `ac100_rsb_probe()` allocates state, initializes the regmap, and registers both children.
- Dependencies: `sunxi-rsb`, `regmap`, OF matching, `devm_mfd_add_devices()`.
- Integration role: minimal parent driver that exposes the shared register map while keeping codec and RTC functions as separate child drivers.
- Risks: no IRQ or PM setup is handled here, so those concerns must be fully covered by children or hardware defaults; the regmap access tables define the effective register ABI and must stay synchronized with hardware blocks.
- Study notes: the file explicitly treats audio and RTC as logically separate subsystems that only share transport; the writable/volatile tables are the main source of truth for register accessibility.
