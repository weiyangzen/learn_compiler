## `sources/bpf-next/drivers/platform/x86/inspur_platform_profile.c`
- Purpose: WMI-backed platform profile driver for Inspur systems, exposing Linux `platform_profile` modes through BIOS GUID `596C31E3-332D-43C9-AEE9-585493284F5D`.
- Key symbols: `inspur_wmi_perform_query()` wraps `wmidev_evaluate_method()` and enforces buffer type/size; method IDs `INSPUR_WMI_GET_POWERMODE`/`SET_POWERMODE`; profile translation between Inspur EC values and `PLATFORM_PROFILE_*`.
- Dependencies/integration: ACPI/WMI, `platform_profile` core, registered from `inspur_wmi_probe()` via `devm_platform_profile_register()`.
- Risks/study notes: protocol is rigidly 4-byte buffers; unexpected ACPI object type/length or unknown mode values become `-EINVAL`; EC return code in `ret_code[0]` maps failures to `-EBADRQC`.

## `sources/bpf-next/drivers/platform/x86/intel/Kconfig`
- Purpose: top-level Kconfig menu for Intel x86 platform drivers plus direct config entries for individual drivers.
- Important configuration: sources subdirectories (`atomisp2`, `ifs`, `int1092`, `int3472`, `pmc`, `pmt`, `wmi`, etc.); selects and depends-on chains define which buses/subsystems are mandatory.
- Integration role: controls which objects in `drivers/platform/x86/intel/Makefile` build, and encodes module names in help text.
- Risks/study notes: some options hard-depend on exact built/module states of other drivers (`CHARGER_BQ24190`, `USB_ROLES_INTEL_XHCI`, `TYPEC_MUX_PI3USB30532`), so config mismatches can silently suppress feature availability.

## `sources/bpf-next/drivers/platform/x86/intel/Makefile`
- Purpose: build glue for Intel platform drivers and Intel subdirectories.
- Important symbols: `obj-$(CONFIG_...) += subdir/` for grouped subsystems; `intel-target-*` lists per-driver objects; `INTEL_OBJ_TARGET` macro prefixes single-object modules as `intel-<name>.o`.
- Integration role: maps Kconfig symbols to produced module names like `intel_hid`, `intel_vbtn`, `intel_vsec_tpmi`.
- Risks/study notes: the generated prefixing means source file names and module names differ; reading Kconfig help text alongside this Makefile is necessary to track resulting module artifacts.

## `sources/bpf-next/drivers/platform/x86/intel/atomisp2/Kconfig`
- Purpose: config for AtomISP2 support helpers on Bay Trail/Cherry Trail.
- Important configuration: hidden `INTEL_ATOMISP2_PDX86` umbrella symbol, selectable by `INTEL_ATOMISP2_LED` and `INTEL_ATOMISP2_PM`; PM driver excludes `INTEL_ATOMISP`.
- Integration role: enables LED repurposing driver and dummy/power-management PCI driver.
- Risks/study notes: both drivers are platform-specific workaround drivers rather than full ISP enablement.

## `sources/bpf-next/drivers/platform/x86/intel/atomisp2/Makefile`
- Purpose: builds the AtomISP2 helper modules.
- Important symbols: `intel_atomisp2_led-y := led.o`, `intel_atomisp2_pm-y += pm.o`.
- Integration role: produces `intel_atomisp2_led` and `intel_atomisp2_pm` modules keyed by Kconfig.
- Risks/study notes: simple mapping only; no composite multi-file internals beyond one source each.

## `sources/bpf-next/drivers/platform/x86/intel/atomisp2/led.c`
- Purpose: DMI-matched platform shim that instantiates a `leds-gpio` device for AtomISP2 camera LEDs and forces them off at boot.
- Important symbols: `atomisp2_led_systems[]` DMI table, `gpiod_lookup_table` entries for ASUS models, `platform_device_register_resndata()` for `"leds-gpio"`.
- Dependencies/integration: DMI, GPIO lookup tables, LED subsystem, platform device creation; soft dependency on `asus_nb_wmi` so this loads after firmware turns the LED on.
- Risks/study notes: hardcoded GPIO mappings mean support is limited to listed systems; failed platform-device registration leaves only lookup removal cleanup path.

## `sources/bpf-next/drivers/platform/x86/intel/atomisp2/pm.c`
- Purpose: PCI dummy driver whose only job is to power-gate the Intel ISP into D3/D3cold for power savings and S0ix entry.
- Important symbols: `isp_set_power()` uses IOSF MBI PMC register `ISPSSPM0`; suspend path disables CSI ports, saves PCI state, then power-gates.
- Dependencies/integration: PCI, runtime PM, `iosf_mbi`, device PM ops; binds Intel PCI IDs `0x0f38` and `0x22b8`.
- Risks/study notes: relies on polling hardware state within 50 ms; comments note config-space access is lost after power-gating, so ordering is critical.

## `sources/bpf-next/drivers/platform/x86/intel/bxtwc_tmu.c`
- Purpose: Broxton Whiskey Cove PMIC TMU interrupt driver for alarm wake support.
- Important symbols: IRQ handler reads/acks `BXTWC_TMUIRQ`; probe unmasks wake/system alarm bits; suspend/resume toggle `enable_irq_wake()`.
- Dependencies/integration: parent `intel_soc_pmic` provides `regmap`; platform IRQ and PM sleep hooks.
- Risks/study notes: driver mostly handles interrupt plumbing, not higher-level alarm programming; remove path remasks both first- and second-level TMU interrupt sources.

## `sources/bpf-next/drivers/platform/x86/intel/bytcrc_pwrsrc.c`
- Purpose: power-source state/debug driver for Bay Trail Crystal Cove PMIC, with optional `power_supply` registration.
- Important symbols: cached/reset-cleared `resetsrc0`, `resetsrc1`, `wakesrc`; debugfs show helpers; `crc_pwrsrc_psy_get_property()` reports `ONLINE` when USB or DC is present.
- Dependencies/integration: PMIC `regmap`, debugfs, `power_supply`, platform IRQ, firmware property `linux,register-pwrsrc-power_supply`.
- Risks/study notes: clearing `WAKESRC` early is functional, not just diagnostic; comment notes stale bit 0 can turn reboot into poweroff on some tablets.

## `sources/bpf-next/drivers/platform/x86/intel/chtdc_ti_pwrbtn.c`
- Purpose: Dollar Cove TI PMIC power-button input driver.
- Important symbols: threaded IRQ reads `CHTDC_TI_SIRQ_REG`, reports `KEY_POWER` press/release via `SIRQ_PWRBTN_REL`.
- Dependencies/integration: parent PMIC regmap, input subsystem, wake IRQ helpers.
- Risks/study notes: driver stores regmap in `dev->drvdata` rather than a dedicated struct; error handling is minimal but straightforward.

## `sources/bpf-next/drivers/platform/x86/intel/chtwc_int33fe.c`
- Purpose: pseudo-driver for ACPI `INT33FE` that instantiates I2C clients and software nodes for Cherry Trail Type-C/fuel-gauge plumbing.
- Important symbols: software nodes for `max17047`, `fusb302`, `pi3usb30532`, connector/altmode topology; `cht_int33fe_add_nodes()` wires missing firmware graph pieces; DMI gate `cht_int33fe_typec_ids`.
- Dependencies/integration: ACPI/I2C enumeration, regulator presence check, PCI GPU fwnode lookup for DisplayPort child `DD04`, type-C related client drivers.
- Risks/study notes: deliberately works around BIOS defects, including duplicate MAX17047 enumeration; probe can defer on missing mux software node or VBUS regulator; several integration steps depend on external driver registration order.

## `sources/bpf-next/drivers/platform/x86/intel/crystal_cove_charger.c`
- Purpose: passes through Crystal Cove PMIC external-charger interrupt as a nested Linux IRQ.
- Important symbols: custom `irq_chip` with bus lock/sync unlock writing `MCHGRIRQ_REG`; linear irqdomain with one child IRQ; top handler acks `CHGRIRQ_REG`.
- Dependencies/integration: PMIC regmap, irqdomain, nested IRQ infrastructure, platform IRQ.
- Risks/study notes: this is not a charger/power-supply driver; correctness depends on masking second-level IRQ before enabling first-level IRQ.

## `sources/bpf-next/drivers/platform/x86/intel/ehl_pse_io.c`
- Purpose: PCI enumerator for Elkhart Lake PSE GPIO/Timed I/O, creating auxiliary devices for child feature drivers.
- Important symbols: `ehl_pse_io_dev_create()` slices BAR0 into 4 KiB windows, assigns MSI vectors, uses `__devm_auxiliary_device_create()`.
- Dependencies/integration: PCI MSI, auxiliary bus, external header `linux/ehl_pse_io_aux.h` for shared names/data struct.
- Risks/study notes: expects exactly two IRQ vectors and fixed BAR layout; failure after first child creation leaves devm to clean up.

## `sources/bpf-next/drivers/platform/x86/intel/hid.c`
- Purpose: Intel HID ACPI event driver handling hotkeys, optional 5-button array, and sometimes tablet-mode switch reporting.
- Important symbols: ACPI/DSM method abstraction (`intel_hid_execute_method()`, `intel_hid_evaluate_method()`), keymaps, DMI allowlists for button array and VGBS/tablet mode, `notify_handler()`.
- Dependencies/integration: ACPI notifications, input/sparse-keymap, suspend/wakeup, DMI, `dual_accel_detect.h`.
- Risks/study notes: behavior is heavily platform-gated because firmware is inconsistent; dynamic switch enablement on first event avoids bad VGBS values; wake behavior differs depending on `wakeup_mode` and presence of button-array input device.

## `sources/bpf-next/drivers/platform/x86/intel/ifs/Kconfig`
- Purpose: config switch for Intel In-Field Scan support.
- Important configuration: requires Intel x86 SMP 64-bit CPUs.
- Integration role: builds `intel_ifs` module, exposing low-level CPU validation interfaces.
- Risks/study notes: Kconfig help already signals runtime dependency on Intel-provided scan images.

## `sources/bpf-next/drivers/platform/x86/intel/ifs/Makefile`
- Purpose: build file for Intel IFS.
- Important symbols: `intel_ifs-y := core.o load.o runtest.o sysfs.o`.
- Integration role: single module aggregating device registration, firmware load, test execution, and sysfs control.
- Risks/study notes: none beyond the source split.

## `sources/bpf-next/drivers/platform/x86/intel/ifs/core.c`
- Purpose: module init/exit and miscdevice registration for supported IFS test types.
- Important symbols: CPU match table keyed by `X86_FEATURE_CORE_CAPABILITIES`; per-test descriptors `scan_test`, `array_test`, `sbaf_test`; `ifs_devices[]` defines misc node names/groups.
- Dependencies/integration: reads capability MSRs, allocates `ifs_pkg_auth` sized to `topology_max_packages()`, registers only tests exposed by `MSR_INTEGRITY_CAPS`.
- Risks/study notes: generation for array tests comes from CPU ID `driver_data`; partial registration failure triggers `ifs_cleanup()` for all devices.

## `sources/bpf-next/drivers/platform/x86/intel/ifs/ifs.h`
- Purpose: shared ABI/header for Intel IFS internals, including long in-source documentation.
- Important symbols: MSR numbers, packed unions for hash/auth/test status encodings, `ifs_test_caps`, `ifs_test_msrs`, runtime state `struct ifs_data`, and `struct ifs_device`.
- Dependencies/integration: used by `core.c`, `load.c`, `runtest.c`, `sysfs.c`; exposes helper accessors from `miscdevice` back to enclosing `ifs_device`.
- Risks/study notes: comments define user-visible sysfs contract and software-defined error codes (`0xFD`, `0xFE`); unions are central to decoding hardware protocol.

## `sources/bpf-next/drivers/platform/x86/intel/ifs/load.c`
- Purpose: firmware-image loader and authentication pipeline for IFS/SBAF test content.
- Important symbols: metadata search `find_meta_data()`, generation-aware copy/auth paths, `validate_ifs_metadata()`, `ifs_load_firmware()`.
- Dependencies/integration: firmware loader, Intel microcode parsing/sanity helpers, MSR writes for hash/chunk authentication, per-package scheduling for gen0 via work/completion.
- Risks/study notes: multiple global pointers (`ifs_header_ptr`, `ifs_hash_ptr`, `ifs_test_image_ptr`) mean serialization matters; generation 2 path retries authentication on interrupt error 5 and invalidates prior stride state before reloading.

## `sources/bpf-next/drivers/platform/x86/intel/ifs/runtest.c`
- Purpose: executes SAF, array BIST, and SBAF tests on a target core using synchronized sibling-thread MSR writes.
- Important symbols: `wait_for_sibling_cpu()`, `doscan()`, `ifs_test_core()`, `ifs_array_test_core()`, `ifs_sbaf_test_core()`, `do_core_test()`.
- Dependencies/integration: `stop_core_cpuslocked()`, tracepoints from `trace/events/intel_ifs.h`, MSR protocol defined in `ifs.h`.
- Risks/study notes: forward-progress heuristics and timeouts prevent infinite retry loops; only first SMT thread reports results; tests can leave status as `SCAN_NOT_TESTED` for many restartable hardware conditions.

## `sources/bpf-next/drivers/platform/x86/intel/ifs/sysfs.c`
- Purpose: serializes user-triggered IFS actions and exposes test state via sysfs.
- Important symbols: semaphore `ifs_sem`; attributes `details`, `status`, `run_test`, `current_batch`, `image_version`; exported attribute arrays `plat_ifs_attrs` / `plat_ifs_array_attrs`.
- Dependencies/integration: calls `do_core_test()` and `ifs_load_firmware()` from sysfs stores.
- Risks/study notes: the semaphore is the only visible cross-file guard against running tests while reloading firmware; array-BIST devices intentionally omit batch/image attributes.

## `sources/bpf-next/drivers/platform/x86/intel/int0002_vgpio.c`
- Purpose: fake GPIO controller for ACPI `INT0002`, translating PMC PME wake events into a gpiolib/ACPI interrupt source.
- Important symbols: single meaningful GPIO line `GPE0A_PME_B0_VIRT_GPIO_PIN`, custom immutable irqchip, direct shared IRQ handler reading/writing GPE registers at fixed I/O ports.
- Dependencies/integration: ACPI wakeup handler, gpiolib-acpi, Bay Trail/Cherry Trail SoC helpers.
- Risks/study notes: not a real GPIO device; suspend logic delays `enable_irq_wake()` until s2idle-style suspend because parent IRQ is often shared with ACPI GPE.

## `sources/bpf-next/drivers/platform/x86/intel/int1092/Kconfig`
- Purpose: config entry for Intel SAR BIOS/ACPI driver.
- Important configuration: only depends on ACPI.
- Integration role: enables sysfs-facing modem SAR policy bridge driver.
- Risks/study notes: user space is expected to consume its outputs and push policy to modem over another channel.

## `sources/bpf-next/drivers/platform/x86/intel/int1092/Makefile`
- Purpose: builds the SAR module.
- Important symbols: `obj-$(CONFIG_INTEL_SAR_INT1092) += intel_sar.o`.
- Integration role: single-source module.
- Risks/study notes: none.

## `sources/bpf-next/drivers/platform/x86/intel/int1092/intel_sar.c`
- Purpose: reads modem SAR configuration/device-mode data from ACPI DSM and exposes current state through sysfs.
- Important symbols: `update_sar_data()`, `parse_package()`, `sar_get_device_mode()`, `sar_get_data()`, attributes `intc_data` and `intc_reg`, ACPI notify handler for `SAR_EVENT`.
- Dependencies/integration: `intel_sar.h` data model, ACPI DSM UUID/method IDs, platform device sysfs group.
- Risks/study notes: malformed per-mode packages are skipped rather than failing whole parse; ownership is manual `kzalloc`/`kfree`, so cleanup correctness matters on probe failure and remove.

## `sources/bpf-next/drivers/platform/x86/intel/int1092/intel_sar.h`
- Purpose: shared constants and data structures for the Intel SAR driver.
- Important symbols: DSM command IDs, UUID, bounds (`MAX_DEV_MODES`, `MAX_REGULATORY`), structs describing per-mode SAR tables and driver context.
- Dependencies/integration: consumed by `intel_sar.c`.
- Risks/study notes: `supported_data` is defined in the context but not used in the visible implementation.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/Kconfig`
- Purpose: config for Intel Skylake `INT3472` camera power-controller support.
- Important configuration: depends on ACPI/common clock/I2C/GPIOLIB/LEDS/REGULATOR and selects `MFD_CORE`, `REGMAP_I2C`.
- Integration role: covers both discrete GPIO-controlled designs and TPS68470 PMIC-backed designs, including ChromeOS vs Windows paths.
- Risks/study notes: help text explicitly warns that some ChromeOS systems require built-in (`Y`) availability because dependent devices need early OpRegion support.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/Makefile`
- Purpose: builds three INT3472 module groups.
- Important symbols: `intel_skl_int3472_discrete`, `intel_skl_int3472_tps68470`, and `intel_skl_int3472_common`.
- Integration role: splits common helpers from discrete and TPS68470-specific probe paths.
- Risks/study notes: consumers need the common namespace exports available for the other two modules.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/clk_and_regulator.c`
- Purpose: helper library for discrete INT3472 clock and regulator registration.
- Important symbols: `_DSM` GUID `img_clk_guid`, `skl_int3472_enable_clk()`, custom `clk_ops`, `skl_int3472_register_regulator()`.
- Dependencies/integration: ACPI DSM or GPIO-backed clock control, clk/clkdev APIs, GPIO-enabled regulators, `platform_data/x86/int3472.h`.
- Risks/study notes: regulator ops are intentionally empty except GPIO-backed enable semantics; `software_node_register_node_group()` behavior is assumed elsewhere, and frequency comes from ACPI `SSDB` buffer parsing.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/common.c`
- Purpose: shared ACPI parsing helpers for INT3472 drivers.
- Important symbols: `skl_int3472_get_acpi_buffer()`, `skl_int3472_fill_cldb()`, `skl_int3472_get_sensor_adev_and_name()`, all exported under namespace `INTEL_INT3472`.
- Dependencies/integration: ACPI buffer objects, dependent consumer lookup, devm-allocated sensor I2C name string.
- Risks/study notes: `CLDB` larger than expected is treated as fatal; caller must manage returned ACPI device ref from `get_sensor_adev_and_name()`.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/discrete.c`
- Purpose: main driver for discrete INT3472 camera controllers that map ACPI GPIO resources into sensor GPIOs, clocks, LEDs, and regulators.
- Important symbols: GPIO `_DSM` GUIDs, `int3472_get_con_id_and_polarity()`, `skl_int3472_handle_gpio_resources()`, `int3472_discrete_parse_crs()`.
- Dependencies/integration: ACPI resource walking, temporary GPIO lookup tables, helper modules from `clk_and_regulator.c` and `led.c`, DMI quirks.
- Risks/study notes: firmware is inconsistent enough that GPIO type remapping and polarity inversion are platform-specific; the driver increments `ngpios` per resource to align with `_DSM` function numbering, so ordering matters.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/discrete_quirks.c`
- Purpose: DMI quirk table for discrete INT3472 systems.
- Important symbols: Lenovo Miix 510 quirk setting `avdd_second_sensor = "i2c-OVTI2680:00"`.
- Dependencies/integration: consumed by `discrete.c` during probe.
- Risks/study notes: tiny file but affects regulator consumer mapping for multi-sensor power rails.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/led.c`
- Purpose: LED registration helper for discrete INT3472 GPIO LEDs.
- Important symbols: `int3472_led_set()`, `skl_int3472_register_led()`, lookup publication via `led_add_lookup()`.
- Dependencies/integration: LED class, GPIO descriptor, sensor name from discrete driver context.
- Risks/study notes: generated LED names sanitize `:` to `_`; unregister path also releases GPIOs.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/tps68470.c`
- Purpose: INT3472 path for systems where the ACPI device maps to a TPS68470 PMIC.
- Important symbols: `skl_int3472_tps68470_calc_type()` distinguishes ChromeOS vs Windows from `CLDB`; `skl_int3472_fill_clk_pdata()` builds flexible consumer list; probe adds different MFD cells by platform type.
- Dependencies/integration: I2C regmap, TPS68470 MFD core, board data lookup from `tps68470_board_data.c`, GPIO lookup tables/software nodes.
- Risks/study notes: Windows path is ordering-sensitive: clock cell first, regulators second, GPIO last, because dependency clearing happens in GPIO registration.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/tps68470.h`
- Purpose: board-data interface for INT3472 TPS68470 systems.
- Important symbols: `struct int3472_tps68470_board_data` with regulator pdata, GPIO software node, and lookup tables; `int3472_tps68470_get_board_data()`.
- Dependencies/integration: shared between probe logic and board-data definitions.
- Risks/study notes: flexible array of lookup-table pointers means table instances are static elsewhere.

## `sources/bpf-next/drivers/platform/x86/intel/int3472/tps68470_board_data.c`
- Purpose: static board-specific regulator/GPIO wiring data for TPS68470-backed INT3472 systems.
- Important symbols: many `regulator_init_data` blocks, GPIO lookup tables for specific sensors, optional software node for MSI daisy-chain GPIO property, DMI-based `int3472_tps68470_board_data_table`.
- Dependencies/integration: used by `tps68470.c` to populate MFD child platform data and GPIO lookup tables.
- Risks/study notes: device match requires both DMI match and exact `dev_name`; same platform can expose different `INT3472` instance names, hence separate Surface Go vs Go 3 entries.

## `sources/bpf-next/drivers/platform/x86/intel/ishtp_eclite.c`
- Purpose: ISHTP client/ACPI OpRegion bridge for ECLite firmware running on Intel ISH.
- Important symbols: command/data OpRegion handlers, message headers/protocol, async work for ACPI `_DSM` event invocation and reset recovery, `ecl_ishtp_cl_event_cb()`.
- Dependencies/integration: ISHTP client API, ACPI address space handlers for IDs `0x9E`/`0x9F`, ACPI device `INTC1035`, waitqueue-synchronized firmware reads/writes.
- Risks/study notes: protocol bounds are enforced against fixed 384-byte OpRegion buffer; suspend removes OpRegions except for S0 target; reset path fully tears down and re-establishes the client link.

## `sources/bpf-next/drivers/platform/x86/intel/mrfld_pwrbtn.c`
- Purpose: Merrifield/Basin Cove PMIC power-button input driver.
- Important symbols: IRQ handler reads `BCOVE_PBSTATUS`, reports `KEY_POWER`, then unmasks PMIC IRQ bits; probe enables wake IRQ.
- Dependencies/integration: Intel PMIC regmap and PMIC-specific register definitions, input subsystem, wake IRQ helpers.
- Risks/study notes: threaded IRQ is shared; explicit PMIC unmasking in handler/probe is required for repeated button delivery.

## `sources/bpf-next/drivers/platform/x86/intel/oaktrail.c`
- Purpose: legacy OakTrail platform extras providing rfkill switches and EC-backed backlight control.
- Important symbols: fixed EC addresses/masks for radios and backlight, `oaktrail_rfkill_new()`, `oaktrail_backlight_init()`, DMI gate with optional `force` parameter.
- Dependencies/integration: ACPI EC ops, rfkill, backlight, synthetic platform device/driver pair.
- Risks/study notes: almost everything is hardcoded EC protocol; `set_backlight_brightness()` compares a `u8` against `< 0`, which is meaningless but harmless; load is rejected unless DMI matches or `force=1`.

## `sources/bpf-next/drivers/platform/x86/intel/plr_tpmi.c`
- Purpose: exposes TPMI Performance Limit Reasons per die/CPU via debugfs.
- Important symbols: mailbox offsets and `PLR_RUN_BUSY`, `plr_read_cpu_status()`, `plr_clear_cpu_status()`, `plr_status_show()`/write handler.
- Dependencies/integration: auxiliary TPMI device, shared TPMI platform data/resource APIs, debugfs, `tpmi_power_domains.h` and CPU/package topology.
- Risks/study notes: all CPU mailbox accesses are mutex-serialized per die; writing `0` to `status` clears both die-level and per-core PLR state; invalid-header dies are skipped.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/Kconfig`
- Purpose: config for Intel PMC core and its SSRAM telemetry helper.
- Important configuration: `INTEL_PMC_CORE` depends on PCI, ACPI, and PMT telemetry; selects `INTEL_PMC_SSRAM_TELEMETRY`.
- Integration role: enables the primary PMC debug/power-management driver plus hidden SSRAM telemetry support.
- Risks/study notes: the help text shows this is a broad platform facility, not a single-feature driver.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/Makefile`
- Purpose: build rules for PMC core/platform-driver pair and SSRAM telemetry module.
- Important symbols: `intel_pmc_core-y` aggregates per-platform files like `adl.o`, `mtl.o`, `ptl.o`; separate `intel_pmc_core_pltdrv.o`.
- Integration role: platform-specific register maps compile into the common PMC core module.
- Risks/study notes: split between core and platform-driver objects matters when tracing entrypoints.

## `sources/bpf-next/drivers/platform/x86/intel/pmc/adl.c`
- Purpose: Alder Lake platform descriptor file supplying register/bitfield maps to the generic PMC core.
- Important symbols: PFEAR/LTR/LPM/status bit maps, `adl_reg_map`, and `adl_pmc_dev` with suspend/resume hooks from Cannon Lake path.
- Dependencies/integration: consumed by PMC core via `core.h`; mostly static data, no probe logic here.
- Risks/study notes: this file is data-heavy rather than algorithm-heavy; correctness hinges on register-offset/bit-name tables matching hardware because they back debug/status reporting and low-power diagnostics.
