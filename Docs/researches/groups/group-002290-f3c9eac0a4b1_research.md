## `sources/bpf-next/drivers/mfd/intel-lpss-acpi.c`
Purpose: ACPI transport wrapper for Intel LPSS controllers; it maps ACPI IDs to `intel_lpss_platform_info` presets and hands resource discovery off to the shared LPSS core.  
Important symbols/configuration: per-platform `property_entry`/`software_node` tables encode SPI type, UART register layout, and I2C timing; `intel_lpss_acpi_ids[]` binds many ACPI HIDs to `spt_*`, `bxt_*`, `apl_*`, and `cnl_*` descriptors.  
Dependencies/integration/risk: depends on `intel_lpss_probe()`, `intel_lpss_remove()`, and exported `intel_lpss_pm_ops`; probe clones static info, fills `mem`/`irq`, then enables runtime PM. Main risk is correctness of ACPI ID to timing/clock mapping, since this file hardcodes per-SoC properties with little validation.

## `sources/bpf-next/drivers/mfd/intel-lpss-pci.c`
Purpose: PCI transport wrapper for Intel LPSS, analogous to the ACPI file but driven by PCI IDs and with a large SoC/device matrix.  
Important symbols/configuration: `quirk_ids[]` supplies per-system fixes like `QUIRK_IGNORE_RESOURCE_CONFLICTS` and `QUIRK_CLOCK_DIVIDER_UNITY`; many `intel_lpss_platform_info` presets describe clock rates and software-node properties; `intel_lpss_pci_ids[]` is the primary hardware binding table.  
Dependencies/integration/risk: uses PCI enablement, IRQ vector allocation, bus mastering, and then calls `intel_lpss_probe()`; runtime PM policy differs from ACPI path by doing `pm_runtime_put()`/`allow()`. Biggest maintenance risk is the huge ID table plus duplicated property blocks, which makes omissions or wrong SoC reuse easy.

## `sources/bpf-next/drivers/mfd/intel-lpss.c`
Purpose: shared Intel LPSS MFD core that interprets LPSS private registers, creates child controllers (I2C/UART/SPI and optional iDMA64), registers clocks, exposes PM QoS latency controls, and handles suspend/resume.  
Important symbols/configuration: `struct intel_lpss`, private register offsets like `LPSS_PRIV_*`, capability decoding in `intel_lpss_assign_devs()`, device creation via `mfd_add_devices()`, divider/gate clock tree setup, and PM ops in `intel_lpss_pm_ops`.  
Dependencies/integration: expects caller-populated `intel_lpss_platform_info` from ACPI/PCI wrappers; integrates with `clk`, `clkdev`, `debugfs`, PM QoS, `ida`, and MFD children named `"i2c_designware"`, `"dw-apb-uart"`, `"pxa2xx-spi"`, and `LPSS_IDMA64_DRIVER_NAME`.  
Risks/study notes: capability register drives child selection, so bad `caps` reads break enumeration; clock tree teardown is manual and error paths matter; suspend logic preserves all private regs but treats UART specially to avoid console-related failures.

## `sources/bpf-next/drivers/mfd/intel-lpss.h`
Purpose: shared interface for LPSS transport drivers and core.  
Important symbols/configuration: quirk flags `QUIRK_IGNORE_RESOURCE_CONFLICTS` and `QUIRK_CLOCK_DIVIDER_UNITY`; `struct intel_lpss_platform_info` carries resource pointers, clock metadata, quirks, and software-node pointer; exports `intel_lpss_probe/remove` and `intel_lpss_pm_ops`.  
Dependencies/integration/risk: small but central ABI between `intel-lpss-acpi.c`, `intel-lpss-pci.c`, and the core; study how `quirks`, `clk_con_id`, and `swnode` are consumed in `intel-lpss.c`.

## `sources/bpf-next/drivers/mfd/intel-m10-bmc-core.c`
Purpose: common Intel MAX 10 BMC support shared by transport drivers, mainly synchronized system-register access, sysfs exposure, firmware-state gating, and MFD child registration.  
Important symbols/configuration: `m10bmc_fw_state_set()`, `m10bmc_sys_read()`, and `m10bmc_sys_update_bits()` guard handshake ranges during secure update with `bmcfw_lock`; sysfs attributes export BMC/fw versions and MAC data via `m10bmc_dev_groups`.  
Dependencies/integration: relies on `struct intel_m10bmc` / platform info from `<linux/mfd/intel-m10-bmc.h>`, `regmap`, and `devm_mfd_add_devices()`; transport drivers populate `regmap`, `dev`, and platform descriptor before calling `m10bmc_dev_init()`.  
Risks/study notes: access blocking only applies when `handshake_sys_reg_nranges > 0`; callers must handle `-EBUSY` during secure update windows.

## `sources/bpf-next/drivers/mfd/intel-m10-bmc-pmci.c`
Purpose: DFL/PMCI transport for MAX10 BMC on N6000-class hardware, using indirect MMIO register access plus flash bulk read/write helpers.  
Important symbols/configuration: indirect bridge ops `indirect_reg_read/write()`, flash helpers `pmci_flash_bulk_read/write()`, host-MUX control `m10bmc_pmci_set_flash_host_mux()`, `m10bmc_pmci_flash_bulk_ops`, and platform descriptor `m10bmc_pmci_n6000`.  
Dependencies/integration: depends on DFL (`struct dfl_device`), regmap with custom bus ops, the shared core via `m10bmc_dev_init()`, and subdevices `"n6000bmc-hwmon"` / `"n6000bmc-sec-update"`.  
Risks/study notes: flash path is concurrency-sensitive (`flash_mutex`, `flash_busy`) and timeout-heavy; there is explicit cleanup only for the mutex, so understanding devm ownership is important.

## `sources/bpf-next/drivers/mfd/intel-m10-bmc-spi.c`
Purpose: SPI transport for MAX10 BMC on N3000/D5005/N5010 families.  
Important symbols/configuration: regmap windowing over SPI AVMM, legacy-version rejection in `check_m10bmc_version()`, shared CSR map `m10bmc_n3000_csr_map`, and three platform descriptors selecting different MFD child sets and handshake ranges.  
Dependencies/integration: uses `devm_regmap_init_spi_avmm()`, shared core `m10bmc_dev_init()`, and `spi_device_id.driver_data` to choose the platform info.  
Risks/study notes: hardware detection is intentionally narrow and will reject older BMCs; handshake-range configuration materially changes secure-update access behavior.

## `sources/bpf-next/drivers/mfd/intel_pmc_bxt.c`
Purpose: Broxton PMC MFD driver that slices one ACPI-exposed PMC device into IPC, watchdog, P-unit IPC, telemetry, and sysfs control surfaces.  
Important symbols/configuration: exported helpers `intel_pmc_gcr_read64()`, `intel_pmc_gcr_update()`, `intel_pmc_s0ix_counter_read()`, sysfs write-only controls `simplecmd` and `northpeak`, resource partitioning in `intel_pmc_get_resources()`, and child cells `punit`, `tco`, `telem`.  
Dependencies/integration: depends on Intel SCU IPC registration, platform resources laid out by firmware/IFWI, ACPI `INT34D2`, and child drivers like `"intel_punit_ipc"`, `"iTCO_wdt"`, `"intel_telemetry"`.  
Risks/study notes: resource indices are contract-heavy and firmware-specific; several resources are optional, so platform variation matters.

## `sources/bpf-next/drivers/mfd/intel_quark_i2c_gpio.c`
Purpose: splits a single Intel Quark PCI function into DesignWare I2C and DW APB GPIO child devices, while also fabricating clock and software-node metadata they need.  
Important symbols/configuration: DMI-driven I2C timing nodes, GPIO node group with portA properties, fixed 33 MHz I2C clock registration, mutable placeholder resources, and two `mfd_cell`s with ACPI `_ADR` matching.  
Dependencies/integration: uses PCI, MFD, `clkdev`, `software_node_register_node_group()`, and children `"i2c_designware"` / `"gpio-dwapb"`.  
Risks/study notes: resource arrays and cell metadata are file-static and mutated at probe time; that is simple but assumes one device instance or at least non-overlapping lifetime expectations.

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_bxtwc.c`
Purpose: core MFD/IRQ driver for Broxton Whiskey Cove PMIC reached through SCU IPC rather than native I2C.  
Important symbols/configuration: custom regmap byte read/write over IPC, many `regmap_irq_chip` layers for level-1 and chained level-2 domains, admin-only sysfs raw register access (`addr`/`val`), ACPI `_HRV` validation, and child cell groups for thermal/GPIO/region plus TMU/BCU/ADC/charger branches.  
Dependencies/integration: relies on `intel_scu_ipc_dev_*`, `regmap_irq`, shared `struct intel_soc_pmic`, and ACPI ID `INT34D3`.  
Risks/study notes: interrupt topology is the hard part here; there is also an explicit charger-mask hardware workaround, so charger behavior may depend on this driver writing PMIC state correctly.

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_chtdc_ti.c`
Purpose: I2C/regmap-based MFD driver for the Dollar Cove TI PMIC used on Cherry Trail designs.  
Important symbols/configuration: one-level IRQ map in `chtdc_ti_irq_chip`, fixed child set for power button/ADC/thermal/power source/battery/region, and a simple `regmap_config` with single-register reads only.  
Dependencies/integration: standard `i2c`, `regmap`, `regmap_irq`, and `devm_mfd_add_devices()` flow; ACPI HID is `INT33F5`.  
Risks/study notes: minimal policy in this file, so correctness mostly depends on child drivers matching the IRQ/resource numbering.

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_chtwc.c`
Purpose: Cherry Trail Whiskey Cove PMIC core over multi-address I2C, with DMI-based model tagging and top-level IRQ fanout to child devices.  
Important symbols/configuration: custom 16-bit regmap format where upper byte encodes I2C slave address, `_HRV` check for `CHT_WC_HRV`, DMI model table filling `pmic->cht_wc_model`, and child cells for power-source, external charger, region, and LEDs.  
Dependencies/integration: uses `i2c_smbus_*`, `regmap_irq`, ACPI `INT34D3`, and built-in registration via `builtin_i2c_driver`.  
Risks/study notes: address-swizzling by temporarily overwriting `client->addr` is delicate but localized; model-specific behavior is deferred to child drivers via `cht_wc_model`.

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_crc.c`
Purpose: Crystal Cove PMIC MFD driver with BYT/CHT platform split, IRQ setup, PWM lookup publication, and child-device registration.  
Important symbols/configuration: `crystal_cove_config_*` selects cell arrays for Bay Trail vs Cherry Trail, single-level `crystal_cove_irq_chip`, and `crc_pwm_lookup` exports a PWM consumer binding for Intel graphics.  
Dependencies/integration: standard I2C regmap/IRQ flow, platform detection via `soc_intel_is_byt()`, and MFD children for pwrsrc/thermal/BCU/ADC/charger/GPIO/PMIC/PWM depending on platform.  
Risks/study notes: platform split is runtime, not ID-based; IRQ domain bus token is explicitly changed to `DOMAIN_BUS_NEXUS` to avoid clashes with child irqchips.

## `sources/bpf-next/drivers/mfd/intel_soc_pmic_mrfld.c`
Purpose: Basin Cove PMIC IPC-based MFD driver where firmware already demultiplexes level-1 PMIC interrupts into separate platform IRQs.  
Important symbols/configuration: IPC-backed regmap read/write helpers, mutable `irq_level2_resources[]`, and fixed child set `bcove_dev[]` for power, thermal, BCU, ADC, charger, power-source, GPIO, and region.  
Dependencies/integration: depends on SCU IPC accessors, ACPI `INTC100E`, and platform-provided IRQ list.  
Risks/study notes: IRQ resources are global mutable storage, filled per probe; like similar old MFD drivers, this design assumes uncomplicated instancing.

## `sources/bpf-next/drivers/mfd/ioc3.c`
Purpose: SGI IOC3 MFD driver that maps one PCI multifunction ASIC into UARTs, keyboard, Ethernet, 1-wire, RTC, LEDs, etc., with a custom IRQ domain for internal interrupt lines.  
Important symbols/configuration: `ioc3_priv_data`, custom `irq_chip` and domain ops, board-specific setup functions keyed by subsystem ID, and per-function MFD cell/resource tables using offsets into `struct ioc3`.  
Dependencies/integration: heavy PCI and SGI platform coupling (`asm/sn/ioc3.h`, bridge `map_irq`), child drivers like `"ioc3-serial8250"`, `"ioc3-eth"`, `"ioc3-kbd"`, `"sgi_w1"`, and RTC/LED drivers.  
Risks/study notes: board detection chooses very different subdevice layouts; cleanup path manually tears down IRQ domain/fwnode and is worth tracing carefully.

## `sources/bpf-next/drivers/mfd/ipaq-micro.c`
Purpose: companion-controller driver for the iPAQ h3xxx Atmel microcontroller, implementing its framing protocol over UART-like registers and exposing backlight, battery, key, touchscreen, and LED children.  
Important symbols/configuration: TX queueing in `ipaq_micro_tx_msg()`, receive state machine in `micro_process_char()`, ISR `micro_serial_isr()`, synchronous message completion, version/EEPROM probing, and child list `micro_cells`.  
Dependencies/integration: depends on machine-specific register layout from `mach/hardware.h`, platform MMIO resources and IRQ, plus child drivers named `"ipaq-micro-*"`; some symbols are exported for child use.  
Risks/study notes: protocol handling mixes interrupt context, synchronous completion, and a message queue; EEPROM string parsing is simple and assumes firmware formatting.

## `sources/bpf-next/drivers/mfd/iqs62x.c`
Purpose: core MFD/firmware/IRQ driver for Azoteq IQS62x multifunction sensors, with per-product descriptors, async firmware loading, initialization replay, event decoding, and notifier-based fanout to subdrivers.  
Important symbols/configuration: `iqs62x_dev_desc` tables, firmware record parsing into `iqs62x_fw_blk` lists, `iqs62x_dev_init()`, threaded IRQ `iqs62x_irq()`, exported `iqs62x_events[]`, and completion-based gating around ATI and firmware load.  
Dependencies/integration: I2C regmap, request_firmware_nowait, blocking notifier chain, and MFD children such as `"iqs62x-keys"`, `"iqs621-als"`, `"iqs624-pos"`, `"iqs620a-pwm"`, `"iqs620at-temp"`.  
Risks/study notes: this file is stateful and timing-sensitive; initialization intentionally starts in streaming mode, caches reset/ATI events, and ignores most events until ATI completes.

## `sources/bpf-next/drivers/mfd/janz-cmodio.c`
Purpose: PCI carrier-board MFD driver for Janz CMOD-IO, instantiating user-specified MODULbus modules as child devices.  
Important symbols/configuration: module parameters `modules[]`/`num_modules`, `cmodio_setup_subdevice()` building three resources per child (MODULbus BAR, control BAR, shared IRQ), and sysfs `modulbus_number` exposing carrier hex-switch position.  
Dependencies/integration: uses PLX-based PCI IDs, `struct janz_cmodio_onboard_regs`, `janz_platform_data`, and MFD core; actual child names come directly from module parameters.  
Risks/study notes: device model is operator-configured rather than autodetected, so wrong module strings or counts will mis-enumerate hardware.

## `sources/bpf-next/drivers/mfd/kempld-core.c`
Purpose: core driver for Kontron PLD devices, handling low-level indexed I/O access, mutex arbitration with firmware, PLD info discovery, sysfs exposure, and feature-based child registration.  
Important symbols/configuration: exported `kempld_read{8,16,32}` / `write{8,16,32}` and mutex helpers, generic info/registration callbacks in `kempld_platform_data_generic`, huge DMI table plus `force_device_id`, and feature-mask to child-name mapping.  
Dependencies/integration: platform device may come from DMI-created synthetic device or ACPI `KEM0000`/`KEM0001`; child drivers are `"kempld-i2c"`, `"kempld-wdt"`, `"kempld-gpio"`, `"kempld-uart"`.  
Risks/study notes: hardware mutex handling is essential and partly board-specific; detection logic tries DMI and ACPI in parallel and intentionally rejects duplicate ACPI probing when a DMI-created device already exists.

## `sources/bpf-next/drivers/mfd/khadas-mcu.c`
Purpose: Khadas MCU core over I2C/regmap, primarily exposing user-memory and optional fan-control child devices.  
Important symbols/configuration: `khadas_mcu_reg_volatile()` and `khadas_mcu_reg_writeable()` define the register policy; `khadas_mcu_probe()` always adds `"khadas-mcu-user-mem"` and conditionally adds `"khadas-mcu-fan-ctrl"` if DT has `#cooling-cells`.  
Dependencies/integration: pure devm I2C/regmap/MFD flow, matched from DT `"khadas,mcu"`.  
Risks/study notes: functionality here is thin; most behavior is delegated to children, so register access policy is the main thing to verify.

## `sources/bpf-next/drivers/mfd/lm3533-core.c`
Purpose: LM3533 MFD core handling regmap access, chip enable GPIO, boost configuration, output routing sysfs, and child creation for ALS, backlights, and LEDs.  
Important symbols/configuration: exported helpers `lm3533_read/write/update`, boost setters, HVLED/LVLED routing helpers, visibility-filtered sysfs attributes `output_hvled*` / `output_lvled*`, and child arrays `lm3533_*_devs`.  
Dependencies/integration: depends on platform data (`struct lm3533_platform_data`) rather than DT, I2C regmap, GPIO descriptor for HWEN, and child drivers `"lm3533-als"`, `"lm3533-backlight"`, `"lm3533-leds"`.  
Risks/study notes: init does not fail if some child registration helpers return errors unless sysfs creation or base setup fails, so partial-population behavior is worth checking.

## `sources/bpf-next/drivers/mfd/lm3533-ctrlbank.c`
Purpose: helper library for LM3533 control banks, exporting per-bank enable/disable and brightness/current/PWM configuration APIs for child drivers.  
Important symbols/configuration: `lm3533_ctrlbank_*` functions compute bank-relative register addresses from control-bank ID and validate current/PWM ranges against device limits.  
Dependencies/integration: entirely layered on the core helper exports from `lm3533-core.c`; no probe path, just exported symbol surface for backlight/LED children.  
Risks/study notes: this is effectively an internal ABI; register layouts and range constants matter because children likely trust these helpers completely.

## `sources/bpf-next/drivers/mfd/lochnagar-i2c.c`
Purpose: I2C core for Cirrus Logic Lochnagar boards, identifying board generation, applying regmap patches, and populating OF child devices after reset/boot synchronization.  
Important symbols/configuration: per-generation `lochnagar_config` with register-map policy and patch list, boot polling in `lochnagar_wait_for_boot()`, and exported `lochnagar_update_config()` for Lochnagar2 analogue-path synchronization.  
Dependencies/integration: uses reset/present GPIOs, DT match data for `cirrus,lochnagar1/2`, regmap with strict readable/volatile filters, and `devm_of_platform_populate()` rather than explicit MFD cell arrays.  
Risks/study notes: this is firmware-sensitive; device ID comes from reading the reset register after boot, and analogue-path updates require lock-held two-step toggling plus poll.

## `sources/bpf-next/drivers/mfd/loongson-se.c`
Purpose: controller/MFD driver for the Loongson Security Engine, managing controller commands, per-engine command buffers in coherent DMA memory, interrupt completion, and child enumeration for RNG/TPM engines.  
Important symbols/configuration: `struct loongson_se`, controller command format `loongson_se_controller_cmd`, exported APIs `loongson_se_send_engine_cmd()` and `loongson_se_init_engine()`, DMA partitioning strategy, and child cells `"loongson-rng"` / `"tpm_loongson"`.  
Dependencies/integration: ACPI-matched platform device `LOON0011`, MMIO, coherent DMA, multiple IRQs, and external users of the exported engine API defined in `<linux/mfd/loongson-se.h>`.  
Risks/study notes: DMA memory layout is implicit and reused creatively (`engine0` buffer backing command buffers); interrupt/completion behavior and engine initialization ordering are the key areas to study.
