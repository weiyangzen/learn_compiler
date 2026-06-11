## `sources/bpf-next/drivers/platform/x86/oxpec.c`
- Purpose: platform driver for OneXPlayer/AOKZOE/OrangePi handhelds. It exposes EC-backed fan control via `hwmon`, turbo/turbo-LED sysfs knobs, and battery charge-control extensions via `power_supply_ext`.
- Important symbols/configuration: `enum oxp_board` plus `dmi_table[]` select per-model EC layouts; EC register constants such as `OXP_SENSOR_*`, `OXP_TURBO_*`, `OXP_X1_CHARGE_*`; `oxp_psy_ext` adds `CHARGE_BEHAVIOUR` and `CHARGE_CONTROL_END_THRESHOLD`; `oxp_ec_chip_info` defines `fan` and `pwm` hwmon channels.
- Dependencies/integration: relies on ACPI EC access (`ec_read`, `ec_write`, global ACPI lock), DMI matching, `hwmon`, sysfs attribute groups, and ACPI battery hook registration. Init uses `platform_create_bundle()` only after DMI and CPU vendor checks pass.
- Risks: `read_from_ec()` returns early on `ec_read()` failure without releasing the ACPI global lock; the byte-assembly logic is non-obvious and register-order sensitive; many features branch on global `board`, so a bad DMI match exposes wrong EC registers; `oxp_psy_prop_is_writeable()` always returns true even for unsupported properties.
- Study notes: read the file as three feature blocks: EC helpers, user-facing controls (`tt_toggle`, `tt_led`, hwmon PWM), then battery extension support. The per-board scaling logic in `oxp_pwm_input_{read,write}()` is the main hardware-compatibility layer.

## `sources/bpf-next/drivers/platform/x86/p2sb.c`
- Purpose: provides `p2sb_bar()` so other x86 code can obtain BAR0 resources for hidden Intel P2SB devices, even when BIOS hides them from normal PCI enumeration.
- Important symbols/configuration: `P2SBC`/`P2SBC_HIDE` control hiding; `p2sb_cpu_ids[]` remaps devfn for Goldmont; `p2sb_resources[8]` caches per-function BAR0 resources; `fs_initcall_sync(p2sb_fs_init)` pre-caches resources early.
- Dependencies/integration: depends on PCI core scanning/removal helpers, CPU matching, and exports `p2sb_bar()` via `EXPORT_SYMBOL_GPL`. It is infrastructure for other drivers, not a standalone platform device.
- Risks: cache is global and keyed by `bus->dev.id` plus function number; only BAR0 is preserved; if BIOS leaves P2SB visible, reads bypass cache and depend on the live PCI device; hidden-device scan must carefully serialize with PCI rescan/remove, hence the explicit lock.
- Study notes: the core flow is `p2sb_cache_resources()` at init, then `p2sb_bar()` choosing cached or live reads depending on `p2sb_hidden_by_bios`.

## `sources/bpf-next/drivers/platform/x86/panasonic-laptop.c`
- Purpose: legacy Panasonic laptop ACPI hotkey/brightness/platform-feature driver with input, backlight, sysfs, optical-drive power, and resume-state restoration.
- Important symbols/configuration: ACPI methods `HINF`, `SQTY`, `SINF`, `SSET`, `\\_SB.ECWR`; `struct pcc_acpi` stores cached SINF-derived state; `panasonic_keymap[]` maps firmware hotkeys; `pcc_attr_group` exposes many sysfs controls; `pcc_backlight_ops` routes vendor backlight control.
- Dependencies/integration: integrates with ACPI notify handlers, backlight core, sparse-keymap input, optional ACPI video ownership checks, i8042 filtering for duplicate volume keys, and an auxiliary platform device for optical-drive power control.
- Risks: state is cached in `pcc_acpi` and replayed on resume, so stale values or failed ACPI writes can desync software vs firmware; several sysfs stores ignore ACPI call return values after validation; `acpi_pcc_retrieve_biosdata()` trusts `SQTY`/`SINF` consistency except for a guarded off-by-one workaround.
- Study notes: the driver is built around the SINF package. Probe reads `SQTY`, allocates `sinf`, populates input/backlight/sysfs, then installs ACPI and i8042 hooks.

## `sources/bpf-next/drivers/platform/x86/pcengines-apuv2.c`
- Purpose: board-setup driver for PC Engines APU2/APU3/APU4 systems. It does not implement GPIO logic itself; it instantiates GPIO, LED, and polled-key platform devices plus software-node descriptions.
- Important symbols/configuration: `apu2_gpio_regs[]` and `apu2_gpio_names[]` define AMD FCH GPIO mappings; software nodes `apu2_led*`, `apu2_keys_node`, `apu2_front_button_swnode` describe LEDs and the restart button; DMI table maps multiple BIOS naming variants to the same `board_apu2`.
- Dependencies/integration: requires the AMD FCH GPIO driver, `leds-gpio`, and `gpio-keys-polled`; `MODULE_SOFTDEP` asks those providers to load first.
- Risks: all variants reuse one GPIO layout, so any board-specific deviation would break all consumers; software-node registration must succeed before child pdev registration; failure paths manually unwind three platform devices plus node groups.
- Study notes: this file is mostly declarative data plus an init-time “wire-up” routine. The interesting part is how software nodes are used to describe child devices without firmware tables.

## `sources/bpf-next/drivers/platform/x86/pmc_atom.c`
- Purpose: Intel Atom PMC support for Bay Trail/Cherry Trail SoCs. It maps PMC MMIO, exposes debugfs power-state views, registers PMC platform clocks, installs a power-off hook, and adds s2idle diagnostics.
- Important symbols/configuration: `struct pmc_reg_map` and the various `*_map[]` tables decode PMC status bits; `pmc_device` is a global singleton; `byt_data`/`cht_data` carry clock and register-map variants; `pmc_power_off()` drives ACPI PM1 into S5.
- Dependencies/integration: scans PCI devices manually rather than binding as a PCI driver, because the PMC function belongs to an MFD owned elsewhere; integrates with debugfs, suspend/s2idle ACPI helpers, DMI critical-clock quirks, and the `clk-pmc-atom` platform device.
- Risks: global singleton state means no multi-device support; `ioremap()` success is required before any helper works; s2idle diagnostics only log and do not remediate blockers; DMI-based “critical clock” behavior changes downstream clock registration semantics.
- Study notes: mentally split this into five parts: variant tables, low-level MMIO access, debugfs decoders, clock/suspend helpers, and early `device_initcall()` discovery.

## `sources/bpf-next/drivers/platform/x86/portwell-ec.c`
- Purpose: Portwell EC driver for certain ITE-based boards, exposing GPIO, hwmon temperature/voltage sensors, and a watchdog over a fixed I/O range.
- Important symbols/configuration: fixed EC I/O window `0xe300`; `pwec_master_data` describes all possible sensors; `pwec_board_info_*` masks board-visible channels; `pwec_gpio_chip`, `pwec_chip_info`, and `ec_wdt_dev` register the three subsystem frontends.
- Dependencies/integration: uses DMI to choose sensor masks unless `force=1`; requests the I/O region, verifies firmware vendor string `"PWG"`, then registers with GPIO, hwmon, and watchdog subsystems from one platform device.
- Risks: watchdog device is global/static rather than per-instance; GPIO direction changes are intentionally disabled because they are unsafe on some boards; forcing load bypasses DMI safety and assumes the default full sensor map; suspend/resume only toggles watchdog if it is active.
- Study notes: `pwec_read16_stable()` and `pwec_wdt_get_timeleft()` are small but important anti-rollover patterns worth reusing when reading split EC counters.

## `sources/bpf-next/drivers/platform/x86/quickstart.c`
- Purpose: ACPI Direct App Launch button driver for `PNP0C32` devices. It exposes a single generic key input plus a `button_id` sysfs attribute derived from firmware `GHID`.
- Important symbols/configuration: `quickstart_data` stores the GHID-derived `id` and input device; `quickstart_keymap[]` intentionally maps scancode `0x1` to `KEY_UNKNOWN`; `QUICKSTART_EVENT_RUNTIME` is the expected notify event.
- Dependencies/integration: depends on ACPI notify handlers, sparse-keymap input, wakeup initialization, and ACPI netlink event generation. The GHID evaluation also flushes pending wake-related notifications.
- Risks: all button semantics are delegated to userspace, so kernel behavior is intentionally generic; only GHID buffer lengths 1, 2, or 4 are accepted; unexpected ACPI notify values are logged as errors.
- Study notes: the file is small. The main design choice is exposing vendor-defined button identity to userspace instead of hardcoding per-model meanings.

## `sources/bpf-next/drivers/platform/x86/redmi-wmi.c`
- Purpose: WMI hotkey driver for Xiaomi Redmibook laptops, translating 32-byte WMI event payloads into input events.
- Important symbols/configuration: GUID `46C93E13-EE9B-4262-8488-563BCA757FEF`; `redmi_wmi_keymap[]` mixes real keys and ignored firmware events; AI button handling uses `AI_KEY_VALUE_MASK` to distinguish press/release positions.
- Dependencies/integration: WMI bus driver with `.notify`, sparse-keymap input, and a mutex guarding multi-event key sequences. `no_singleton = true` allows multiple WMI devices.
- Risks: payload parsing assumes little-endian 32-bit scancodes at the start of a buffer of at least 32 bytes; unknown codes are only `dev_dbg()`, so missing mappings are quiet in production; AI key is special-cased because firmware does not use the normal autorelease model.
- Study notes: most of the file is the keymap. Runtime logic is simple: validate buffer, decode scancode, find entry, apply the AI quirk, report via sparse-keymap.

## `sources/bpf-next/drivers/platform/x86/samsung-galaxybook.c`
- Purpose: modern Samsung Galaxy Book ACPI driver covering keyboard backlight, firmware attributes, battery charge threshold, platform profile/performance mode, privacy “block recording”, ACPI notifications, and hotkey interception.
- Important symbols/configuration: `struct sawb` models the binary ACPI request/response buffer; `galaxybook_acpi_method()` is the central transport over `CSFI`/`CSXI`; feature IDs such as `GB_SASB_*`, `GB_GUNM_*`, `GB_GUDS_*` drive subcommands; firmware-attributes sysfs is built dynamically per supported feature.
- Dependencies/integration: integrates with LED class, firmware attributes class, platform profile, battery hook/power-supply extension, ACPI notify handlers, i8042 filtering/workqueues, and input switch reporting for camera lens cover semantics.
- Risks: many features depend on undocumented ACPI protocols and exact response lengths/status bytes; multiple paths rely on correct feature-enable ordering, explicitly documented in probe; hotkey handling mixes ACPI notifications and i8042 scan filtering, increasing cross-subsystem coupling.
- Study notes: treat this as a protocol driver. Start with `galaxybook_acpi_method()`, then each feature block layers its own get/set framing on top of that common SAWB transport.

## `sources/bpf-next/drivers/platform/x86/samsung-laptop.c`
- Purpose: legacy Samsung laptop driver for SABI/SwSmi firmware interfaces, providing backlight, rfkill, performance mode, USB charging, lid handling, keyboard backlight LEDs, battery life extender, debugfs command access, and suspend/hibernate quirks.
- Important symbols/configuration: `sabi_configs[]` describes two firmware protocol families; `sabi_command()` is the core BIOS interface; `samsung_laptop` aggregates all platform state; platform sysfs attributes include `performance_level`, `battery_life_extender`, `usb_charge`, and `lid_handling`.
- Dependencies/integration: combines raw BIOS memory scanning at `0xf0000`, backlight, rfkill, LED, power-supply extension, debugfs, DMI quirks, PM notifier callbacks, and ACPI video backlight ownership checks.
- Risks: this is heavily firmware-specific and depends on finding signatures in BIOS-mapped memory; debugfs intentionally exposes arbitrary SABI command execution; multiple global/static entry points (`samsung_platform_device`, module params) reflect older driver architecture; failure paths are long and layered.
- Study notes: the two key abstractions are the SABI transport and the per-firmware command table. Most higher-level features are thin wrappers around `sabi_command()` plus sysfs or subsystem glue.

## `sources/bpf-next/drivers/platform/x86/samsung-q10.c`
- Purpose: minimal backlight driver for Samsung Q10/Q20/Q25 and Dell Latitude X200 systems using EC ACPI methods `_Q63` and `_Q64` to step brightness down/up.
- Important symbols/configuration: `SAMSUNGQ10_BL_MAX_INTENSITY` is 7; `ec_handle` is captured once from `ec_get_handle()`; `samsungq10_bl_set_intensity()` always walks from max-dim to the requested level by issuing repeated ACPI calls.
- Dependencies/integration: DMI whitelist plus optional `force`; registers only a `backlight_device` on a simple platform bundle.
- Risks: brightness setting is inefficient and state-blind because it replays a fixed number of “down” then “up” events rather than reading current hardware state; only systems exposing the expected EC ACPI hooks will work.
- Study notes: this is a small compatibility driver. The core assumption is that `_Q63` decrements and `_Q64` increments backlight level.

## `sources/bpf-next/drivers/platform/x86/sel3350-platform.c`
- Purpose: platform support for the SEL-3350 mainboard, creating GPIO-backed LEDs and two GPIO-backed mains power-supply devices.
- Important symbols/configuration: GPIO lookup tables map Broxton community pins to `leds-gpio` and to ACPI device `SEL0003`; `sel3350_power_get_property()` derives `HEALTH`, `PRESENT`, and `ONLINE` from paired detect/good GPIOs; `sel3350_leds_pdata` enumerates ten LEDs.
- Dependencies/integration: uses ACPI match `SEL0003`, GPIO descriptor lookup tables, `leds-gpio` child platform device registration, and `power_supply` registration for A/B PSUs.
- Risks: probe manually adds global lookup tables and a child platform device, so cleanup ordering matters; the power-supply semantics assume active-low detect/good wiring exactly as declared in the lookup table.
- Study notes: useful example of composing generic subsystem drivers from lookup tables rather than implementing LED logic directly.

## `sources/bpf-next/drivers/platform/x86/serdev_helpers.h`
- Purpose: header-only helpers for platform/x86 code that needs to locate a serdev controller when ACPI UART enumeration is broken and a quirk only created the controller side.
- Important symbols/configuration: `get_serdev_controller_from_parent()` walks a fixed child-name path `host -> uart-ctrl -> port -> serdev-ctrl`; `get_serdev_controller()` finds the ACPI UART device by HID/UID first, then resolves the physical node and delegates to the parent walker.
- Dependencies/integration: uses ACPI device lookup, generic device-tree-like child lookup by name, and reference counting with `get_device()` / `put_device()`.
- Risks: the child-name walk is topology- and naming-convention-dependent; failures are logged loudly and return `ERR_PTR`; callers must understand ownership of returned refs.
- Study notes: this is glue for quirk paths, not a full driver. The comments explain the intended call chain clearly.

## `sources/bpf-next/drivers/platform/x86/serial-multi-instantiate.c`
- Purpose: pseudo-driver that instantiates multiple I2C or SPI client devices from one ACPI fwnode, for firmware that describes several serial children under one ACPI node.
- Important symbols/configuration: `struct smi_node` declares bus type and per-instance type/IRQ metadata; `smi_get_irq()` abstracts GPIO/APIC/auto IRQ sourcing; static `smi_node` tables map ACPI HIDs like `BSG1160`, `CSC3551`, `INT3515`, `TXNW2781` to client lists.
- Dependencies/integration: depends on ACPI serial-bus resource enumeration, I2C and SPI core helpers, and ACPI match data. Removal unregisters all dynamically created children.
- Risks: instance arrays must match firmware resource counts exactly, including dummy placeholders for alias/nonexistent entries; auto-detect mode prefers I2C for backward compatibility, which intentionally hides possible SPI resources; IRQ optionality is encoded in flags and must align with device driver expectations.
- Study notes: the driver is a generic factory. The important thing to study is how firmware-specific tables stay declarative while `smi_i2c_probe()` and `smi_spi_probe()` do the common work.

## `sources/bpf-next/drivers/platform/x86/siemens/Kconfig`
- Purpose: build-time menu for Siemens SIMATIC IPC platform support and its battery-monitoring variants.
- Important symbols/configuration: top-level `SIEMENS_SIMATIC_IPC`; shared battery core `SIEMENS_SIMATIC_IPC_BATT`; hardware-specific battery frontends for Apollo Lake, Elkhart Lake, and F7188X/Nuvoton GPIO.
- Dependencies/integration: battery variants depend on both the common battery driver and the relevant pinctrl/GPIO provider (`PINCTRL_BROXTON`, `PINCTRL_ELKHARTLAKE`, `GPIO_F7188X`, `PINCTRL_ALDERLAKE`).
- Risks: defaults chain off the parent symbols, so enabling the class driver tends to pull battery support in automatically when dependencies exist.
- Study notes: the Kconfig mirrors the source split: one class/orchestrator driver, one common battery core, and board-family adapters.

## `sources/bpf-next/drivers/platform/x86/siemens/Makefile`
- Purpose: declares which Siemens platform objects are built for each Kconfig symbol.
- Important symbols/configuration: straightforward `obj-$(CONFIG_...) += ...` mappings for `simatic-ipc`, common battery core, and the three battery frontend variants.
- Dependencies/integration: ties directly to the Kconfig options above.
- Risks: none in logic; it is purely build wiring.
- Study notes: useful for seeing the intended module names and which pieces are standalone loadable modules.

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-apollolake.c`
- Purpose: Apollo Lake-specific adapter for Siemens CMOS battery monitoring.
- Important symbols/configuration: `simatic_ipc_batt_gpio_table_127e` maps three GPIO lines across `apollolake-pinctrl.0/.1`; probe/remove simply delegate to the common `simatic_ipc_batt_{probe,remove}()`.
- Dependencies/integration: requires the common battery core and Apollo Lake pinctrl provider; `MODULE_SOFTDEP` reflects that.
- Risks: hardcoded GPIO indices mean this is only valid for the targeted hardware family.
- Study notes: this file is intentionally thin; almost all behavior lives in `simatic-ipc-batt.c`.

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-elkhartlake.c`
- Purpose: Elkhart Lake-specific adapter for Siemens CMOS battery monitoring.
- Important symbols/configuration: `simatic_ipc_batt_gpio_table_bx_21a` maps battery GPIOs on ACPI GPIO controllers `INTC1020:04` and `INTC1020:01`; probe/remove delegate to common helpers.
- Dependencies/integration: common battery core plus Elkhart Lake pinctrl driver.
- Risks: same hardcoded-GPIO caveat as the Apollo Lake adapter.
- Study notes: identical pattern to the Apollo Lake variant, differing only in the lookup table.

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-f7188x.c`
- Purpose: Nuvoton/F7188X-based adapter for Siemens CMOS battery monitoring, selecting among several GPIO layouts based on `platform_data.devmode`.
- Important symbols/configuration: three lookup tables (`227g`, `bx_39a`, `bx_59a`); `batt_lookup_table` is chosen in probe by `SIMATIC_IPC_DEVICE_*` enum.
- Dependencies/integration: relies on common battery core, F7188X GPIO, and sometimes Intel pinctrl GPIOs for the third “meter” line.
- Risks: uses a module-global `batt_lookup_table`, so it assumes one active device/layout at a time; unsupported `devmode` returns `-ENODEV`.
- Study notes: unlike the other adapters, this one contains real selection logic instead of being a fixed wrapper.

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt.c`
- Purpose: common Siemens CMOS battery-monitoring core. It reads battery state either from GPIOs or a fixed I/O port, caches readings for 24 hours, and exposes them via hwmon.
- Important symbols/configuration: `priv` is a static singleton carrying `devmode`, GPIOs, cached state, and last update time; battery states are represented as pseudo-millivolt levels `3000/2750/0`; `simatic_ipc_batt_probe()` handles multiple device families.
- Dependencies/integration: shared by the hardware-specific adapter modules via exported probe/remove symbols; integrates with GPIO lookup tables, optional I/O port access at `0x404D`, and hwmon registration.
- Risks: singleton `priv` means no safe multi-instance support; the 24-hour cache intentionally delays updates; GPIO meter line polarity depends on `devmode`; removal only unregisters lookup tables because all other resources are devm-managed.
- Study notes: the interesting design choice is treating a 3-state battery health indication as a hwmon voltage input plus low-critical threshold.

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt.h`
- Purpose: tiny shared header exposing the common Siemens battery probe/remove helpers.
- Important symbols/configuration: two function declarations taking `struct platform_device *` and optional `struct gpiod_lookup_table *`.
- Dependencies/integration: included by the three hardware-specific battery frontend modules.
- Risks: none; it is a narrow interface.
- Study notes: this confirms the intended layering: adapters only supply lookup tables and call into the common core.

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc.c`
- Purpose: Siemens SIMATIC IPC class/orchestrator driver. It identifies the station type from DMI and spawns platform devices for LEDs, watchdog, and battery monitoring, plus requests extra modules like hwmon/watchdog drivers.
- Important symbols/configuration: `device_modes[]` maps `station_id` to `led_mode`, `wdt_mode`, `batt_mode`, and `extra_modules`; `register_platform_devices()` chooses platform device names like `simatic-ipc_batt_f7188x`; `simatic_ipc_whitelist[]` limits matching to Siemens systems.
- Dependencies/integration: depends on external `simatic_ipc_find_dmi_entry_helper()` and platform-data enums from `linux/platform_data/x86/simatic-ipc.h`; it is the central launcher for the Siemens platform subtree.
- Risks: unsupported station IDs warn and return `-EINVAL`; partial device-registration failures do not show a full unwind path here; behavior is entirely table-driven, so wrong DMI decoding propagates to all child device choices.
- Study notes: start from `device_modes[]`; that table explains the whole Siemens platform stack and which auxiliary modules each station family expects.

## `sources/bpf-next/drivers/platform/x86/silicom-platform.c`
- Purpose: platform driver for Silicom appliances with a MEC170x EC, exposing multicolor LEDs, GPIOs, hwmon fan/temperature readings, and a few sysfs controls such as EFUSE status and EC-triggered power cycle.
- Important symbols/configuration: indirect EC I/O at `0x0800`; board-specific `silicom_platform_info` selected by DMI; multicolor LED definitions (`plat_0222_*`, `cordoba_*`) describe LED-to-channel mappings; `silicom_gpio_chip` maps MEC channels to named GPIO lines; sysfs attributes are `efuse_status`, `uc_version`, and `power_cycle`.
- Dependencies/integration: uses DMI to choose one of several board layouts, then creates a platform bundle and registers with LED multicolor, GPIO, and hwmon subsystems. All indirect EC access is serialized by `mec_io_mutex`.
- Risks: a large amount of behavior depends on hardcoded channel maps and active-low semantics; global `__initdata` pointers (`silicom_led_info`, `silicom_gpiochip`, `silicom_gpio_channels`) assume one selected platform layout; `power_cycle_store()` triggers hardware action on any nonzero write.
- Study notes: the file mixes board description and driver logic. The reusable core is the MEC indirect port access layer; the rest is mostly declarative mapping of channels to subsystem objects.
