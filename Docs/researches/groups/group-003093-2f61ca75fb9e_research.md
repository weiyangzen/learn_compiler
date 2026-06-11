## `sources/bpf-next/drivers/platform/x86/touchscreen_dmi.c`
- Purpose/integration: DMI-driven fixup layer for x86 touchscreen devices with bad or incomplete firmware descriptions. `struct ts_dmi_data` carries an ACPI name prefix, property table, and optional `efi_embedded_fw_desc`; `touchscreen_dmi_table[]` maps many specific DMI signatures to those fixups, and `ts_dmi_init()` registers an I2C bus notifier early enough to attach software-node properties before ACPI-enumerated clients probe.
- Key symbols/deps/risks: property tables encode touchscreen geometry/orientation plus vendor flags like `silead,home-button`, pen support, and firmware names; some entries provide only embedded firmware metadata. `ts_parse_props()` also supports a kernel cmdline override via `i2c_touchscreen_props=` and gives cmdline data precedence while copying DMI firmware info if present. Risks are mostly maintenance and matching fragility: the file relies on hand-sorted tables, `ts_dmi_data.embedded_fw` must remain the first member, `strstarts(client->name, ts_data->acpi_name)` is prefix-based, and cmdline parsing only distinguishes bool/u32/string by `=` and leading digit.

## `sources/bpf-next/drivers/platform/x86/tuxedo/Kconfig`
- Purpose/integration: top-level TUXEDO platform-driver Kconfig stub; it currently just pulls in `drivers/platform/x86/tuxedo/nb04/Kconfig`.
- Key symbols/deps/risks: no direct symbols here, only inclusion structure. Study note: this is a namespace root for future TUXEDO x86 drivers rather than a selectable menu itself.

## `sources/bpf-next/drivers/platform/x86/tuxedo/Makefile`
- Purpose/integration: top-level build glue for TUXEDO platform drivers, always descending into `nb04/`.
- Key symbols/deps/risks: `obj-y += nb04/` means directory inclusion is unconditional at this level; actual object emission is controlled by symbols inside the subdirectory.

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/Kconfig`
- Purpose/integration: defines `CONFIG_TUXEDO_NB04_WMI_AB`, the NB04 WMI driver exposing keyboard backlight control through a virtual HID LampArray.
- Key symbols/deps/risks: depends on `ACPI_WMI` and `HID`, builds module `tuxedo_nb04_wmi_ab`. Study note: the help text clearly scopes support to board vendor NB04 and to the WMI “AB” device.

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/Makefile`
- Purpose/integration: builds the NB04 module from `wmi_ab.o` and `wmi_util.o`.
- Key symbols/deps/risks: `obj-$(CONFIG_TUXEDO_NB04_WMI_AB) += tuxedo_nb04_wmi_ab.o`; the split shows `wmi_ab.c` owns policy/HID emulation while `wmi_util.c` owns reusable WMI transport helpers.

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_ab.c`
- Purpose/integration: main TUXEDO NB04 driver. It binds a WMI GUID, gates loading further by a tested-device DMI table, allocates a virtual HID device, publishes a hand-written LampArray HID report descriptor, and translates HID LampArray feature reports into TUXEDO WMI keyboard-lighting method calls.
- Key symbols/deps: `tux_report_descriptor` defines the virtual ABI; `sirius_16_ansii_kbl_map[]` and `sirius_16_iso_kbl_map[]` map HID key usages to 3D lamp positions; `tux_ll_driver` implements `start/parse/raw_request`; `handle_lamp_*` routines serve HID GET/SET feature reports; WMI calls are delegated to `tux_wmi_xx_8in_80out()` and `tux_wmi_xx_496in_80out()`.
- Risks/study notes: the HID emulation is very manual and easy to get wrong. Two notable correctness risks visible here are missing bounds validation on `rep->lamp_count` in `handle_lamp_multi_update_report()` and the check `rep->lamp_id[i] > driver_data->lamp_count`, which appears to accept `lamp_id == lamp_count` and then index past the map. More broadly, descriptor sizes, guessed timing/geometry constants, and per-layout hardcoded maps are ABI-sensitive and should be reviewed together with Windows/HID expectations.

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_util.c`
- Purpose/integration: reusable WMI transport wrapper for fixed-size NB04 methods, handling ACPI method evaluation, type checking, and buffer copying.
- Key symbols/deps/risks: `__wmi_method_acpi_object_out()` calls `wmidev_evaluate_method()`, `__wmi_method_buffer_out()` enforces `ACPI_TYPE_BUFFER`, and the exported helpers hardcode method payload sizes of `8->80` and `496->80`. Study note: this layer validates transport shape but does not interpret `return_status`/`return_value` fields from the firmware payloads.

## `sources/bpf-next/drivers/platform/x86/tuxedo/nb04/wmi_util.h`
- Purpose/integration: protocol header for the NB04 WMI interface, defining method IDs, enums, packed unions, and helper prototypes shared by `wmi_ab.c` and `wmi_util.c`.
- Key symbols/deps/risks: `union tux_wmi_xx_8in_80out_*` models `TUX_GET_DEVICE_STATUS`; `union tux_wmi_xx_496in_80out_*` models `TUX_KBL_SET_MULTIPLE_KEYS`; constants describe keyboard layouts, keyboard lighting types, default colors, and app pages. Study note: these packed layouts are the firmware ABI, so field order/size changes are dangerous.

## `sources/bpf-next/drivers/platform/x86/uniwill/Kconfig`
- Purpose/integration: creates the Uniwill submenu and the `CONFIG_UNIWILL_LAPTOP` driver option.
- Key symbols/deps/risks: `UNIWILL_LAPTOP` depends on ACPI/WMI/battery/hwmon/input/multicolor LED/DMI and selects `REGMAP` and `INPUT_SPARSEKMAP`. Study note: the symbol covers many OEM laptops built by Uniwill, not just TUXEDO-branded systems.

## `sources/bpf-next/drivers/platform/x86/uniwill/Makefile`
- Purpose/integration: builds `uniwill-laptop.o` from `uniwill-acpi.o` and `uniwill-wmi.o`.
- Key symbols/deps/risks: the split mirrors the architecture: `uniwill-wmi.c` is the event bridge, `uniwill-acpi.c` is the EC/platform driver and user-facing feature implementation.

## `sources/bpf-next/drivers/platform/x86/uniwill/uniwill-acpi.c`
- Purpose/integration: core Uniwill platform driver. It exposes EC-backed features via sysfs, hwmon, LED multicolor, battery extensions, input hotkeys, suspend/resume state restore, and DMI-scoped feature descriptors; it binds to ACPI device `INOU0000` but only registers after a DMI allowlist match unless `force=1`.
- Key symbols/deps: large sets of `EC_ADDR_*` register constants encode the EC ABI; `struct uniwill_data` holds regmap, feature bitmap, locks, notifier/input state, battery hook, and LED state; `uniwill_ec_bus` wraps ACPI `ECRR`/`ECRW` into regmap; `uniwill_attrs` exposes toggles like `fn_lock`, `super_key_enable`, `rainbow_animation`, `ctgp_offset`, `usb_c_power_priority`; `uniwill_ops`/`uniwill_chip_info` export temperature/fan/PWM hwmon; `uniwill_extension` extends batteries with health and charge threshold; `uniwill_dmi_table[]` maps many boards to feature-set descriptors.
- Risks/study notes: this file is heavily table- and firmware-dependent. The hardcoded EC register map and per-model feature descriptors are the critical integration contract, and `force` mode sets `device_descriptor.features = UINT_MAX`, which can expose unsupported register writes. Suspend/resume correctness depends on explicitly restoring volatile EC state outside regcache. Device-specific probe callbacks (`phxtxx1_probe`, `phxarx1_phxaqf1_probe`) are where hidden feature branching happens, so they are worth reviewing before modifying feature flags.

## `sources/bpf-next/drivers/platform/x86/uniwill/uniwill-wmi.c`
- Purpose/integration: separate WMI event listener that converts Uniwill WMI notifications into a blocking notifier chain consumed by `uniwill-acpi.c`.
- Key symbols/deps/risks: `UNIWILL_EVENT_GUID` is the event GUID; `devm_uniwill_wmi_register_notifier()` provides managed registration; `uniwill_wmi_notify()` accepts integer ACPI payloads and broadcasts the event value. Study note: the file explicitly distrusts the GUID’s uniqueness and therefore avoids using it for autoloading; the DMI-gated ACPI driver manually registers this WMI driver.

## `sources/bpf-next/drivers/platform/x86/uniwill/uniwill-wmi.h`
- Purpose/integration: shared header for Uniwill WMI event codes and registration helpers.
- Key symbols/deps/risks: defines many `UNIWILL_OSD_*` numeric event IDs, including hotkeys, rfkill, DC adapter, battery alerts, fn lock, and keyboard illumination changes; exports notifier-registration and WMI driver init/exit prototypes. Study note: these codes are the logical link between `uniwill-wmi.c` and the `uniwill_keymap[]` / notifier switch in `uniwill-acpi.c`.

## `sources/bpf-next/drivers/platform/x86/uv_sysfs.c`
- Purpose/integration: builds `/sys/firmware/sgi_uv` topology views for HPE/SGI UV systems, including base UV metadata, hub objects, per-hub ports, and parsed PCI topology entries. Initialization is built-in via `device_initcall()` unless compiled as a module.
- Key symbols/deps: global state tracks BIOS heap, enumerated hub/port buffers, ksets, and derived objects; `initial_bios_setup()` installs a UV BIOS heap and retrieves object count; `uv_hubs_init()`, `uv_ports_init()`, and `pci_topology_init()` create kobjects and sysfs files; helpers like `location_to_bpos()` and `cache_obj_to_cnode()` derive hub-to-cnode mappings from firmware location strings and geoid info.
- Risks/study notes: this code is firmware-string and allocation heavy. Manual parsing of topology lines and hub location strings is brittle, cleanup paths are complex, and most state is global. For study, focus on the init/unwind sequence and on how firmware data is transformed into sysfs objects rather than on individual attributes.

## `sources/bpf-next/drivers/platform/x86/winmate-fm07-keys.c`
- Purpose/integration: simple polled input driver for five front-panel buttons on Winmate FM07/FM07P systems, instantiated only after a DMI match and backed by a synthetic platform device.
- Key symbols/deps/risks: `fm07keys_poll()` talks directly to EC I/O ports `0x6c/0x68`, issues `EC_CMD_READ` for `EC_ADDR_KEYS`, and maps five inverted status bits to `KEY_F13`..`KEY_F17`; `fm07keys_probe()` requests I/O regions and uses `input_setup_polling()` with a 20 ms interval. Risks are direct port I/O fragility, polling latency, and dependence on hardcoded EC protocol without interrupts.

## `sources/bpf-next/drivers/platform/x86/wireless-hotkey.c`
- Purpose/integration: tiny ACPI platform driver that exposes airplane-mode / wireless-button presses as `KEY_RFKILL` input events for several ACPI HIDs (`HPQ6001`, `WSTADEF`, `AMDI0051`, `LGEX0815`).
- Key symbols/deps/risks: `wireless_input_setup()` allocates and registers a plain input device; `wl_notify()` only accepts ACPI notify event `0x80` and emits a press/release pair; `module_platform_driver()` handles registration. Study note: everything here is event plumbing, with no state beyond the input device.

## `sources/bpf-next/drivers/platform/x86/wmi-bmof.c`
- Purpose/integration: WMI driver for the standard embedded Binary MOF GUID, exposing the firmware-provided BMOF blob as a read-only sysfs binary attribute `bmof`.
- Key symbols/deps/risks: `wmi_bmof_probe()` calls `wmidev_query_block()` into a `struct wmi_buffer`; `bmof_read()` serves bytes via `memory_read_from_buffer()`; `bmof_bin_size()` derives file size from `buffer->length`; `wmi_bmof_remove()` frees `buffer->data`. Study note: the driver mostly delegates to generic WMI infrastructure and is useful as a firmware-introspection aid.

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/Kconfig`
- Purpose/integration: defines `CONFIG_X86_ANDROID_TABLETS`, the generic fixup driver family for x86 tablets shipped with Android and broken DSDTs.
- Key symbols/deps/risks: depends on I2C/SPI/SERDEV/GPIOLIB/PMIC opregion/ACPI/EFI/PCI and selects LED/power-supply support. The help text explains the core design: instantiate devices and properties in kernel space because firmware descriptions are incomplete or wrong.

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/Makefile`
- Purpose/integration: builds the tablet support stack from the common core plus vendor board tables, and separately builds `vexia_atla10_ec.o`.
- Key symbols/deps/risks: `x86-android-tablets-y := core.o dmi.o shared-psy-info.o acer.o asus.o lenovo.o other.o` shows the main composition; board files contribute `x86_dev_info` tables consumed by `core.c`.

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/acer.c`
- Purpose/integration: Acer board-description file for specific Android-origin tablets. It contributes `x86_dev_info` instances that describe synthetic I2C devices, platform devices, GPIO properties, and optional init/exit hooks.
- Key symbols/deps: `acer_a1_840_info` describes charger, sensors, touchscreen, `intel-int3496`, and shared battery software nodes; `acer_a1_840_init()` finds `chtdc_ti_battery` and attaches a software node with battery properties; `acer_b1_750_info` describes a Novatek touchscreen and BMA250E accelerometer. Dependencies are the common x86 tablet core, GPIO software-node infrastructure, and shared battery metadata from `shared-psy-info.h`.
- Risks/study notes: the A1-840 cleanup intentionally leaks the software-node handle to avoid freeing strings still referenced by another driver, which is a pragmatic but important lifetime caveat. All board descriptions are tightly coupled to ACPI path strings, GPIO indexes, and IRQ routing.

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/asus.c`
- Purpose/integration: Asus board-description file for ME176C and TF103C tablets, again supplying `x86_dev_info` records consumed by the shared core.
- Key symbols/deps: shared ME176C/TF103C data includes `intel-int3496` USB-ID support and `gpio-keys` lid switch software nodes; `asus_me176c_info` wires up charger, fuel gauge, compass, accelerometer, Goodix touchscreen, and a BCM serdev device; `asus_tf103c_info` is similar but uses Atmel touchscreen properties and a different battery setup. Mount matrices and battery software nodes are expressed via static `property_entry`/`software_node` tables.
- Risks/study notes: as with Acer, the fragile parts are ACPI adapter paths, GPIO indices, and IRQ-domain assumptions. The file is best read as declarative board metadata, not as driver logic.

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/core.c`
- Purpose/integration: orchestration layer for the Android-tablet fixup subsystem. It DMI-matches a board entry, registers software-node groups, instantiates synthetic I2C/SPI/platform/serdev devices, and tears everything down in reverse order on remove.
- Key symbols/deps: `x86_android_tablet_get_gpiod()` is the special early-GPIO helper that fabricates a temporary lookup table against the synthetic platform device; `x86_acpi_irq_helper_get()` translates APIC/GPIOINT/PMIC IRQ descriptions into Linux IRQs; `x86_instantiate_*()` helpers create individual device types from `struct x86_dev_info`; `baytrail_gpiochip_nodes[]` and `cherryview_gpiochip_nodes[]` provide reusable software-node names; `x86_android_tablet_probe()` is the central state machine.
- Risks/study notes: this file relies on substantial global state (`*_count`, arrays, node groups, exit handler), manual unwind, and module-init-time behavior where `-EPROBE_DEFER` is not available, so it preloads modules with `request_module()`. Study the lifetime rules around GPIO lookup tables and remove ordering before changing instantiation logic.

## `sources/bpf-next/drivers/platform/x86/x86-android-tablets/dmi.c`
- Purpose/integration: DMI dispatch table for the Android-tablet subsystem. It maps specific vendor/product/BIOS signatures to the `x86_dev_info` descriptors defined in board files.
- Key symbols/deps/risks: `x86_android_tablet_ids[]` covers Acer, Asus, Chuwi, Lenovo, Medion, Nextbook, Vexia, Xiaomi, and others; matches mix exact and partial DMI predicates depending on how generic firmware strings are. Study note: this is the primary device-selection boundary, so match specificity and ordering matter when firmware strings are reused across models.
