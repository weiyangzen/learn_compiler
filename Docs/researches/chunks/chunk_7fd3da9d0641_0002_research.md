# Chunk Research: chunk_7fd3da9d0641_0002

Source path: `sources/linux/drivers/platform/x86/lenovo/thinkpad_acpi.c`
Line range: 9942-12275

## Scope

This chunk is the final large section of `thinkpad_acpi.c`. It starts at the battery sysfs attribute declarations and ACPI battery hook registration, then covers several ThinkPad-specific feature blocks: Lenovo PrivacyGuard LCD shadow, palm/lap proximity sensors, DYTC platform profile, keyboard language, DPRC WWAN antenna type, auxiliary MAC pass-through, and hardware damage detection. It then defines driver and device attribute groups, platform drivers, HKEY event dispatch glue, generic subdriver init/exit infrastructure, ThinkPad/DMI probing, module parameters, module init/exit, and module metadata.

The range begins one line after `DEVICE_ATTR_RW(charge_control_start_threshold)` and therefore inherits battery show/store helpers and the first charge threshold attribute from the previous chunk. The range ends at `module_exit(thinkpad_acpi_module_exit)`, so there is no next in-file code after this chunk.

## APIs And Exported Surface

Battery support in this chunk exports power-supply sysfs attributes through `tpacpi_battery_groups`: `charge_control_end_threshold`, `charge_behaviour`, legacy aliases `charge_start_threshold` and `charge_stop_threshold`, and the inherited `charge_control_start_threshold`. `tpacpi_battery_add()` probes per-battery support and attaches these groups to ACPI battery power-supply devices through `battery_hook`; `tpacpi_battery_remove()` removes them. `tpacpi_battery_init()` clears global `battery_info`, applies a quirk table that forces primary-battery addressing on listed Lenovo models, and registers the hook.

The LCD shadow block registers a `drm_privacy_screen` device when HKEY methods `GSSS` and `SSSS` exist and the `GSSS` capability bit `0x10000` is set. Its `drm_privacy_screen_ops` surface is `lcdshadow_set_sw_state()` and `lcdshadow_get_hw_state()`. It also exposes a procfs subdriver named `lcdshadow` with `read` and `write` methods, where writes accept comma-separated numeric commands and set state `0` or `1`.

The proximity sensor block exposes two read-only sysfs attributes in `proxsensor_attr_group`: `dytc_lapmode` and `palmsensor`. It uses ACPI HKEY methods `DYTC` and `GPSS`, caches presence and state in `has_lapsensor`, `lap_state`, `has_palmsensor`, and `palm_state`, and hides unsupported attributes through `proxsensor_attr_is_visible()`.

The DYTC platform profile block registers Linux platform-profile support with `platform_profile_register()`. Its externally visible operations are `dytc_profile_probe()`, `dytc_profile_get()`, and `dytc_profile_set()` through `dytc_profile_ops`. Supported profile choices are low power, balanced, and performance. The module parameter `profile_force` can override capability selection with off, MMC, or PSC mode.

The keyboard language interface exposes a read/write `keyboard_lang` sysfs attribute when `tp_features.kbd_lang` is set. It maps string tokens such as `be`, `de`, `en`, `fr-ch`, and `jp` to firmware language codes and uses ACPI methods `GSKL` and `SSKL`.

The DPRC block exposes read-only `wwan_antenna_type` when the `DPRC` ACPI method reports type A or B. The auxmac block exposes a read-only string attribute named `auxmac` when a `\MACA` ACPI object returns a usable pass-through MAC string. The HWDD block exposes read-only `hwdd_status` and `hwdd_detail` attributes when hardware damage detection capability is present.

The infrastructure exports platform driver definitions for `tpacpi_pdriver` and `tpacpi_hwmon_pdriver`, driver-level attributes such as `debug_level`, `version`, and `interface_version`, module parameters for feature configuration, ACPI and DMI module aliases, author/version/license metadata, and the module entry points `thinkpad_acpi_module_init()` and `thinkpad_acpi_module_exit()`.

## Control Flow

Subdriver initialization is centralized in `ibms_init[]` and `ibm_init()`. `tpacpi_pdriver_probe()` allocates the input device, detects brightness capabilities, iterates over every `ibm_init_struct`, calls each optional init callback, applies any boot-time procfs command parameter through the subdriver `write` callback, and registers a devm cleanup action. `ibm_init()` treats positive returns and `-ENODEV` as "feature unavailable" rather than fatal, installs ACPI notify handlers when present, creates procfs entries when the subdriver has a `read` callback, and links successful subdrivers into `tpacpi_all_drivers`.

Module initialization starts in `thinkpad_acpi_module_init()`: it sets lifecycle state, reads DMI/firmware identity with `get_thinkpad_model_data()`, rejects unsupported machines with `probe_for_thinkpad()`, prints the banner, checks outdated firmware, initializes EC ACPI handles, creates a workqueue and proc directory, applies firmware bug quirks, registers the main platform device, probes the main platform driver, then creates the hwmon platform bundle. Every failure path calls `thinkpad_acpi_module_exit()` to unwind initialized global resources.

Module exit sets lifecycle state to exiting, unregisters the hwmon bundle, unregisters the main platform driver/device, removes the proc directory, destroys the workqueue, and frees DMI strings. Per-subdriver teardown is handled by `tpacpi_subdrivers_release()`, which iterates `tpacpi_all_drivers` in reverse order and calls `ibm_exit()` to remove ACPI notify handlers, proc entries, and subdriver-specific exit hooks.

HKEY event routing is handled by `tpacpi_driver_event()`. It converts selected firmware events into local subsystem refreshes: brightness and ALSA volume notifications, keyboard backlight hardware brightness changes, adaptive keyboard row changes, lap sensor and DYTC profile refreshes, PrivacyGuard state updates, AMT toggling, camera shutter switch reporting, trackpoint doubletap filter toggling, and platform profile cycling.

The DYTC profile path has several nested control paths. `tpacpi_dytc_profile_init()` queries DYTC version and function capabilities, detects MMC vs PSC mode, adjusts PSC profile encodings for DYTC version 9 or newer, registers a platform profile device, refreshes initial state, and forces balanced PSC mode as a workaround. `dytc_profile_set()` serializes changes with `dytc_mutex`, translates Linux profiles to firmware modes, issues MMC reset/set commands with CQL disable/reenable wrapping when needed, or issues PSC commands directly. `dytc_profile_refresh()` reads current firmware state, translates it back to a Linux profile, updates `dytc_current_profile`, and notifies the platform-profile core when the cached value changes.

## State And Data Model

This chunk stores feature presence, cached hardware state, and registered kernel objects in file-scope globals. Important state includes:

- Battery: `battery_info` inherited from the previous chunk, `tp_features.battery_force_primary`, and the registered `battery_hook`.
- LCD shadow: `lcdshadow_dev`, `lcdshadow_get_handle`, `lcdshadow_set_handle`, and `drm_privacy_screen` `hw_state`/`sw_state`.
- Sensors: `has_palmsensor`, `has_lapsensor`, `palm_state`, `lap_state`, and shared `dytc_version`.
- DYTC profiles: `dytc_current_profile`, `dytc_ignore_event`, `dytc_mutex`, `dytc_capabilities`, `dytc_mmc_get_available`, `dytc_amt_active`, `profile_force`, and PSC mode encoding variables.
- Keyboard/DPRC/auxmac/HWDD: `tp_features.kbd_lang`, `has_antennatype`, `wwan_antennatype`, `auxmac[]`, `hwdd_support_available`, and `ucdd_supported`.
- Driver lifetime: `proc_dir`, `force_load`, `tpacpi_pdev`, `tpacpi_sensors_pdev`, `tpacpi_hwmon`, `tpacpi_pprof`, `tpacpi_inputdev`, `tpacpi_wq`, `tpacpi_all_drivers`, and string fields in `thinkpad_id`.

Firmware state is accessed almost entirely through ACPI evaluation helpers. ACPI method names visible in this chunk include `GSSS`, `SSSS`, `DYTC`, `GPSS`, `GSKL`, `SSKL`, `DPRC`, `HWDD`, and absolute object `\MACA`. DMI state is read through `dmi_get_system_info()`, `dmi_find_device()`, `dmi_walk()`, and `dmi_first_match()`.

Synchronization is selective. LCD shadow operations require the DRM privacy-screen lock. DYTC profile set/refresh paths use `dytc_mutex`; CQL transition events are filtered with `dytc_ignore_event`. Keyboard backlight and camera shutter event updates use locks owned by their earlier chunks. Many simple presence/state flags are initialized during probe and then read locklessly by sysfs visibility or show methods.

## Dependencies

This chunk depends heavily on definitions from earlier in the same file: `struct ibm_struct`, `struct ibm_init_struct`, `tp_features`, `thinkpad_id`, `hkey_handle`, `ec_handle`, `tpacpi_*` global devices, ACPI helper `acpi_evalf()`, DMI quirk helpers, proc dispatch helpers, hotkey event constants, and all earlier subdriver data structures referenced in `ibms_init[]`.

Kernel subsystem dependencies include ACPI, DMI, platform devices/drivers, sysfs attribute groups, procfs, input, LED class, backlight, hwmon, power supply battery hooks, platform profile, DRM privacy screen, workqueues, mutexes, atomics, and module parameter infrastructure.

Several attribute groups in this chunk aggregate earlier groups: `adaptive_kbd_attr_group`, `hotkey_attr_group`, `bluetooth_attr_group`, `wan_attr_group`, `cmos_attr_group`, `thermal_attr_group`, `temp_label_attr_group`, `fan_attr_group`, and `fan_driver_attr_group` are declared before this range. `tpacpi_driver_event()` also calls earlier functionality such as `tpacpi_brightness_notify_change()`, `volume_alsa_notify_change()`, `kbdlight_sysfs_get()`, `adaptive_keyboard_change_row()`, `get_camera_shutter()`, and `platform_profile_cycle()`.

## Risks And Review Notes

- The chunk starts after one battery attribute declaration, so battery API documentation must merge with the previous chunk to avoid omitting `charge_control_start_threshold` and its show/store helpers.
- `tpacpi_battery_add()` returns `-ENODEV` if `device_add_groups()` fails, losing the original error code. That is a deliberate local simplification but makes diagnosis less precise.
- `lcdshadow_exit()` calls `drm_privacy_screen_unregister(lcdshadow_dev)` without a local null check. This relies on the DRM helper accepting null or on `exit` being called only after successful init. `lcdshadow_resume()` and `lcdshadow_read/write()` are more defensive.
- `lcdshadow_write()` calls `drm_privacy_screen_call_notifier_chain()` regardless of whether `lcdshadow_set_sw_state()` returned an error. A failed firmware set could still notify observers.
- `dytc_cql_command()` increments `dytc_ignore_event` before disabling CQL but does not decrement it on local command failure; the decrement is expected through a later thermal completion event in `tpacpi_driver_event()`. Error or event-loss behavior is a cross-path concern.
- `dytc_profile_set()` ignores the return value of `dytc_control_amt()` in the PSC path, so a profile set can report success even if AMT enable/disable failed.
- `convert_profile_to_dytc()` can return success without assigning `*perfmode` if `dytc_capabilities` has neither MMC nor PSC despite the profile being valid. Current init rejects that capability shape unless `profile_force` disables profiles, but the helper itself relies on external invariants.
- `hwdd_support_available` is set when `output & HWDD_NOT_SUPPORTED` is true, which is semantically surprising given the macro name. This may reflect firmware encoding, but it needs confirmation before changing.
- Sysfs show methods for cached DPRC and some sensor values do not refresh hardware state on every read. Updates depend on initialization or HKEY-triggered refresh paths.
- DMI string allocation in `get_thinkpad_model_data()` leaves cleanup to the caller on error, as stated in the function comment. The module init path does call `thinkpad_acpi_module_exit()`, but any future caller must preserve that contract.

## Unresolved Cross-Chunk References

- Previous chunk: battery threshold show/store helpers, `tpacpi_battery_store()`, `tpacpi_battery_show()`, `tpacpi_battery_probe()`, `tpacpi_battery_get_id()`, `battery_info`, and the missing line 9941 `DEVICE_ATTR_RW(charge_control_start_threshold)`.
- Previous chunks: all early subdriver implementations and data structures referenced by `ibms_init[]`, `tpacpi_groups[]`, `tpacpi_hwmon_groups[]`, and `tpacpi_driver_event()`.
- Previous chunks: ACPI event constants such as `TP_HKEY_EV_THM_CSM_COMPLETED`, `TP_HKEY_EV_PRIVACYGUARD_TOGGLE`, `TP_HKEY_EV_AMT_TOGGLE`, and `TP_HKEY_EV_PROFILE_TOGGLE`, plus the hotkey notify machinery that invokes `tpacpi_driver_event()`.
- Previous chunks: global lifecycle and device variables, ACPI handle initialization macros, firmware quirk tables such as `fwbug_list`, and helper macros like `TPID`, `TPID3`, `TPVER`, `TPACPI_ACPIHANDLE_INIT`, and `METHOD_ERR`.
- External kernel code: behavior of `battery_hook_register()`, `drm_privacy_screen_unregister()` on null pointers, `platform_profile_register/remove()`, `platform_profile_cycle()`, and ACPI firmware method semantics must be confirmed outside this file.
