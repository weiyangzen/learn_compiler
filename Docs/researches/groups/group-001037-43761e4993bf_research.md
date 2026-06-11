## `sources/bpf-next/drivers/acpi/video_detect.c`
Purpose: ACPI backlight policy selection. It decides which backlight interface wins on a machine: ACPI video, native GPU, vendor-specific, `nvidia_wmi_ec`, Apple gmux, Dell UART, or none.

Important symbols/configuration: `acpi_video_parse_cmdline()` maps the global `acpi_video_backlight_string` to `enum acpi_backlight_type`. `video_detect_dmi_table[]` is the dominant quirk database; callbacks set `acpi_backlight_dmi`. `find_video()` walks ACPI namespace and accumulates `video_caps` via `acpi_is_video_device()`. `nvidia_wmi_ec_supported()` is `CONFIG_X86`-gated and probes WMI brightness source. Core API is `__acpi_video_get_backlight_type(bool native, bool *auto_detect)`, exported.

Dependencies: ACPI namespace walking, DMI matching, PCI enumeration, WMI brightness GUID/methods, Apple gmux detection, Dell ACPI HID `DELL0501`, ChromeOS EC presence, and `acpi_osi_is_win8()`.

Integration role: Central arbitration point used by ACPI video and native/GPU backlight drivers. It memoizes probe results under `init_mutex` and allows later callers to mark native support via the `native` parameter.

Risks: Large DMI table is maintenance-heavy and order-sensitive. The selection logic intentionally prefers cmdline and DMI over runtime detection, so stale quirks can force wrong behavior. `native_available` is sticky once any caller passes `native=true`, which is deliberate but important for call ordering.

Study notes: The final fallback is nuanced: Win8-era systems return `acpi_backlight_none` instead of vendor to avoid registering broken vendor backlights before GPU KMS/native support appears.

## `sources/bpf-next/drivers/acpi/viot.c`
Purpose: Parses ACPI VIOT and connects endpoints to para-virtual IOMMUs before DMA setup, so endpoint probing can defer until the referenced IOMMU is ready.

Important symbols/configuration: `struct viot_iommu` stores table offset and resolved `fwnode`; `struct viot_endpoint` stores either PCI ranges or MMIO base plus endpoint ID. Global lists: `viot_iommus`, `viot_pci_ranges`, `viot_mmio_endpoints`. `viot_check_bounds()` validates node offsets/lengths. `acpi_viot_early_init()` requests PCI ACS if VIOT exists. `acpi_viot_init()` parses the table. `viot_iommu_configure()` is the runtime entry point for DMA setup.

Dependencies: ACPI VIOT table formats, PCI lookup (`pci_get_domain_bus_and_slot`), ACPI resource lookup for MMIO IOMMUs, firmware node plumbing, and `acpi_iommu_fwspec_init()`. Virtio-IOMMU support is checked with `CONFIG_VIRTIO_IOMMU`.

Integration role: Hooks into generic DMA configuration flow. For PCI devices it walks DMA aliases and computes endpoint IDs relative to VIOT ranges; for platform devices it matches by first MMIO resource start address.

Risks: `acpi_viot_init()` leaks the table reference if `viot_parse_node()` fails early because it returns without `acpi_put_table(hdr)`. Matching MMIO endpoints by exact base address is brittle if firmware resources differ. The parser tolerates unknown nodes and missing IOMMU nodes, which is forward-compatible but can hide firmware problems.

Study notes: Fwnodes may be synthesized for PCI IOMMUs lacking ACPI description, which is critical for later IOMMU subsystem identity matching.

## `sources/bpf-next/drivers/acpi/wakeup.c`
Purpose: Manages ACPI wake-capable devices and a secondary wakeup-handler registry for devices sharing the SCI IRQ.

Important symbols/configuration: `acpi_enable_wakeup_devices()` and `acpi_disable_wakeup_devices()` iterate `acpi_wakeup_device_list`, gate on `dev->wakeup.flags.valid`, sleep-state compatibility, and either `device_may_wakeup()` or `prepare_count`, then toggle GPE wake masks and wake power. `acpi_wakeup_device_init()` initializes button-like wake devices at boot. `acpi_register_wakeup_handler()` / `acpi_unregister_wakeup_handler()` manage `struct acpi_wakeup_handler` list entries; `acpi_check_wakeup_handlers()` runs them.

Dependencies: ACPI wakeup metadata on `struct acpi_device`, GPE helpers, Linux device wakeup API, SCI IRQ globals, and internal ACPI sleep paths.

Integration role: Part of suspend/resume sequencing. The handler API lets non-ACPI drivers disambiguate wake events when their IRQ is shared with the SCI.

Risks: Comments explicitly avoid `acpi_device_lock` in suspend paths; safety depends on no hotplug during S-state transitions. Registered wakeup handlers are assumed quiescent when `acpi_check_wakeup_handlers()` runs and are walked without locking.

Study notes: `acpi_register_wakeup_handler()` is a no-op unless `wake_irq` equals the SCI IRQ, so many callers may “succeed” without actually being registered.

## `sources/bpf-next/drivers/acpi/x86/Makefile`
Purpose: Build composition for x86 ACPI helper code.

Important symbols/configuration: `acpi-x86.o` is built under `CONFIG_ACPI` from `apple.o`, `cmos_rtc.o`, optional `lpss.o` under `CONFIG_PCI`, `s2idle.o`, and `utils.o`. `blacklist.o` is separate and gated by `CONFIG_X86`.

Dependencies: Kbuild config layering means some x86 ACPI helpers are compiled into an ACPI aggregate object while the blacklist logic is independently tied to x86.

Integration role: Shows module/object boundaries: LPSS support is omitted without PCI, and the blacklist logic is not part of `acpi-x86.o`.

Risks: None in logic here; study implication is that symbol availability depends on both ACPI and PCI/X86 configs, not just source presence.

Study notes: Useful for mapping where exported helpers originate during link/debug work.

## `sources/bpf-next/drivers/acpi/x86/apple.c`
Purpose: Converts Apple-specific ACPI `_DSM` properties into standard `_DSD`-style property packages attached to the device’s primary fwnode.

Important symbols/configuration: `apple_prp_guid` identifies Apple’s property `_DSM`. `acpi_extract_apple_properties()` first checks protocol version via function 0 expecting buffer byte `3`, then fetches package data via function 1. It filters valid alternating key/value pairs, repacks them into nested 2-element ACPI packages, stores them in `adev->data.pointer`, and publishes them with `acpi_data_add_props()`.

Dependencies: `x86_apple_machine` gate, ACPI `_DSM` evaluation, bitmap helpers for validity tracking, ACPI object allocation APIs, and fwnode property plumbing.

Integration role: Bridges Apple firmware conventions into generic Linux property consumption so downstream drivers can use standard property APIs rather than Apple-specific `_DSM` parsing.

Risks: Ownership is subtle: `adev->data.pointer` is reassigned to allocated ACPI objects, so lifecycle must match ACPI device lifetime. Invalid property types are silently skipped except for informational logging. The conversion assumes Apple’s alternating key/value package format.

Study notes: Supported value types are only integer, buffer, and string; anything else is dropped during normalization.

## `sources/bpf-next/drivers/acpi/x86/blacklist.c`
Purpose: Early ACPI platform blacklist and DMI-triggered `_REV` override policy.

Important symbols/configuration: `acpi_blacklist[]` matches broken BIOS signatures via OEM/table IDs and revisions. `acpi_blacklisted()` reports known bad firmware, returns whether the error is non-recoverable, calls `early_acpi_osi_init()`, and then applies DMI `_REV` overrides via `acpi_rev_dmi_table[]` if configured. `dmi_enable_rev_override()` logs and calls `acpi_rev_override_setup(NULL)`.

Dependencies: ACPI platform signature matching, DMI matching, optional `CONFIG_ACPI_REV_OVERRIDE_POSSIBLE`, and early ACPI initialization flow.

Integration role: Runs very early to decide whether ACPI should proceed and to apply machine-specific `_REV=5` behavior for systems whose firmware depends on it.

Risks: Static blacklist entries are inherently stale-prone and conservative. `_REV` override is a compatibility quirk that may change firmware behavior beyond the intended subsystem.

Study notes: The file separates “hard” blacklist decisions from softer DMI fixes; a machine can avoid blacklist failure yet still get `_REV` quirks.

## `sources/bpf-next/drivers/acpi/x86/cmos_rtc.c`
Purpose: Installs ACPI CMOS address-space support and optionally creates platform devices for ACPI RTC/TAD nodes.

Important symbols/configuration: `acpi_cmos_rtc_ids[]` matches `ACPI000E` and `ACPI_CMOS_RTC_IDS`. `acpi_cmos_rtc_space_handler()` implements `ACPI_ADR_SPACE_CMOS` reads/writes using `CMOS_READ/WRITE` under `rtc_lock`. `acpi_install_cmos_rtc_space_handler()` installs the handler once. `acpi_cmos_rtc_attach()` installs the handler and creates a platform device; it sets global `cmos_rtc_platform_device_present` when the matched ID’s `driver_data` is zero. `acpi_cmos_rtc_init()` registers the scan handler.

Dependencies: ACPI scan/operation regions, RTC spinlock and CMOS I/O helpers, ACPI platform-device creation.

Integration role: Enables AML accessing CMOS space through a kernel handler and exposes matched ACPI RTC/TAD devices as platform devices for drivers.

Risks: The handler treats `value64` as a byte buffer and writes `DIV_ROUND_UP(bits, 8)` bytes without separately validating access size beyond address range. Handler install is global and first-match wins.

Study notes: `acpi_create_platform_device()` failure is logged but not fatal to namespace scan; the space handler is the more important side effect.

## `sources/bpf-next/drivers/acpi/x86/lpss.c`
Purpose: ACPI enumeration, clock setup, power-management domain, and device-link glue for Intel LPSS devices across Lynxpoint/BayTrail/Braswell/Broadwell generations.

Important symbols/configuration: `struct lpss_device_desc` encodes per-HID behavior: flags, private-register offset/size, extra properties, setup hook, and resume phase. The large `acpi_lpss_device_ids[]` maps ACPI HIDs to those descriptors. Key setup hooks are `lpss_uart_setup()`, `byt_i2c_setup()`, PWM lookup installers, and reset deassertion. `register_device_clock()` builds clock trees from LPSS private registers. `lpss_device_links[]` adds selective supplier/consumer `device_link`s based on `_DEP` and DMI exceptions. PM is handled through `acpi_lpss_pm_domain`, with save/restore of private registers and special IOSF/PMC choreography under `LPSS_QUIRK_ALWAYS_POWER_ON`.

Dependencies: ACPI scan handlers, platform device creation, MMIO mapping, Intel LPSS clock provider, PM runtime/system PM, x86 CPU matching, PMC Atom and IOSF MBI, sysfs, PWM, and property APIs. Large parts are gated by `CONFIG_X86_INTEL_LPSS`; a stub handler exists otherwise.

Integration role: This is the main bridge from ACPI-enumerated LPSS hardware to Linux platform devices and correct PM semantics. It also exposes latency tolerance control through sysfs and `dev->power.set_latency_tolerance`.

Risks: Very stateful. `acpi_lpss_create_device()` skips devices with missing MMIO by zeroing `platform_id`, intentionally changing later enumeration behavior. Clock registration allocates derived clock names and depends on correct private-register layout. PM ordering is delicate, especially `resume_from_noirq` devices and the PMC/IOSF LPSS-island power quirk. Incorrect `prv_size_override` or MMIO sizing breaks LTR/sysfs access.

Study notes: The file is descriptor-driven; most platform-specific behavior is data, not branching. The fallback non-`CONFIG_X86_INTEL_LPSS` build still registers ID coverage so ACPI core recognizes the namespace objects even without full LPSS support.

## `sources/bpf-next/drivers/acpi/x86/s2idle.c`
Purpose: x86 ACPI suspend-to-idle support centered on the Low Power S0 (`PNP0D80`) device and its vendor-specific or Microsoft `_DSM` interfaces.

Important symbols/configuration: Module params `sleep_no_lps0` and `check_lps0_constraints`. `validate_dsm()` fetches function masks for Microsoft, generic, or AMD UUIDs. `lps0_device_attach()` picks the usable `_DSM`, sets default suspend mode to `PM_SUSPEND_TO_IDLE` when FADT advertises Low Power S0 and no command-line override exists, and marks the EC GPE wake-capable. Constraint collection is split between `lpi_device_get_constraints()` and `_amd()`. `acpi_sleep_run_lps0_dsm()` dispatches entry/exit/screen state calls. `acpi_register_lps0_dev()` / `acpi_unregister_lps0_dev()` maintain `acpi_s2idle_dev_ops` callbacks.

Dependencies: ACPI scan handler, suspend core `platform_s2idle_ops`, DMI/CPU vendor detection, GUID parsing, ACPI `_DSM` evaluation, and ACPI device power-state inspection.

Integration role: Installs ACPI-specific s2idle callbacks with `s2idle_set_ops()`, wraps generic ACPI s2idle phases, and coordinates platform `_DSM` notifications with optional device-specific prepare/check/restore hooks.

Risks: AMD and non-AMD paths use different UUIDs, revisions, and function numbering; the off-by-one adjustment for some AMD HIDs is firmware-quirk-sensitive. Constraint parsing trusts package layout heavily and only partially validates object types. `lpi_constraints_table` is permanently poisoned with `ERR_PTR(-ENODATA)` after one failure.

Study notes: The entry/exit sequence is intentionally asymmetric across generic, Microsoft Modern Standby, and AMD firmware interfaces; reading the order matters more than individual function IDs.

## `sources/bpf-next/drivers/acpi/x86/utils.c`
Purpose: Collection of x86 ACPI quirks: `_STA` overrides, storage D3 heuristics, Android-tablet I2C/serdev/battery quirks, Dell UART special handling, and an `mwait` CPU-idle blacklist.

Important symbols/configuration: `override_status_ids[]` is a CPU/DMI-scoped table that forces ACPI device status present or absent by HID/UID or absolute ACPI path. `acpi_device_override_status()` is the consumer. `force_storage_d3()` enables a Low Power S0 + Zen heuristic for NVMe D3. `acpi_quirk_skip_dmi_ids[]` stores DMI quirk bitmasks controlling I2C, UART, AC/battery, and GPIO event behavior. Exported helpers include `acpi_quirk_skip_i2c_client_enumeration()`, `acpi_quirk_skip_gpio_event_handlers()`, `acpi_quirk_skip_serdev_enumeration()`, and `acpi_quirk_skip_acpi_ac_and_battery()`. `acpi_proc_quirk_mwait_check()` applies a DMI-based `IDLE_NOMWAIT`.

Dependencies: ACPI HID/UID/path matching, DMI, x86 CPU feature/model matching, platform-device creation for Dell UART backlight, optional `CONFIG_X86_ANDROID_TABLETS`, and FADT Low Power S0 flag.

Integration role: Cross-cutting policy layer used by ACPI enumeration and subsystem-specific code to ignore bogus firmware descriptions or prefer native drivers.

Risks: Quirk bits combine multiple behaviors, so DMI matching mistakes have broad effects. `acpi_quirk_skip_serdev_enumeration()` has side effects: matching `DELL0501` also registers a static `dell-uart-backlight` platform device. Status overrides by absolute ACPI path are fragile against firmware renames.

Study notes: The Android-tablet path intentionally skips many ACPI-described peripherals because the real hardware is instantiated elsewhere; “skip” here often means “ignore broken firmware description,” not absence of hardware.

## `sources/bpf-next/drivers/amba/Kconfig`
Purpose: Kconfig entry points for the AMBA core and the Tegra AHB helper.

Important symbols/configuration: `ARM_AMBA` is a bool umbrella. `TEGRA_AHB` depends on `ARM_AMBA`, defaults to `y` on `ARCH_TEGRA`, and is exposed for `COMPILE_TEST`.

Dependencies: Standard Kconfig relationships; `TEGRA_AHB` cannot exist without the AMBA core being enabled.

Integration role: Controls whether `drivers/amba/bus.c` and `tegra-ahb.c` are built.

Risks: Minimal; the main practical detail is that Tegra AHB is default-on only for Tegra architectures.

Study notes: `ARM_AMBA` has no prompt, so it is a hidden internal switch selected elsewhere.

## `sources/bpf-next/drivers/amba/Makefile`
Purpose: Build rules for the AMBA core and Tegra AHB driver.

Important symbols/configuration: `bus.o` is gated by `CONFIG_ARM_AMBA`; `tegra-ahb.o` is gated by `CONFIG_TEGRA_AHB`.

Dependencies: Direct reflection of the Kconfig switches above.

Integration role: Confirms that Tegra AHB is a separate driver layered on top of the AMBA area, not part of the bus core object.

Risks: None in logic.

Study notes: Useful when tracing symbol origins such as `amba_bustype` versus Tegra-specific exported functions.

## `sources/bpf-next/drivers/amba/bus.c`
Purpose: Core Linux AMBA bus implementation: device/driver matching, periphid discovery, probe/remove, DMA/IOMMU configuration, sysfs, and registration helpers.

Important symbols/configuration: `amba_lookup()` matches `struct amba_id` tables, with extra CoreSight UCI checks in `amba_cs_uci_id_match()`. `amba_read_periphid()` powers/maps a device, reads PID/CID registers at the end of the resource window, and captures CoreSight `devarch/devtype`. `amba_match()` lazily populates `periphid` and suppresses permanent read failures by returning `-EPROBE_DEFER`. The bus type is `amba_bustype` with custom `match`, `probe`, `dma_configure`, PM ops, and uevent generation. Public registration helpers include `__amba_driver_register()`, `amba_device_alloc()`, `amba_device_add()`, `amba_device_register()`, and region helpers.

Dependencies: Clock framework (`apb_pclk`), PM domains/runtime PM, reset controls, OF IRQ/clock defaults, ACPI DMA configuration, IOMMU default-domain setup, and generic device core APIs.

Integration role: Foundation for AMBA PrimeCell/CoreSight device enumeration and binding. It mediates both firmware-described devices and manually allocated `amba_device`s.

Risks: `amba_match()` intentionally converts all periphid-read failures to `-EPROBE_DEFER`, which avoids driver-registration failure but can mask permanent hardware/firmware issues. Probe/remove PM bookkeeping is tightly ordered. `driver_override_show()` prints `dev->driver_override` directly, which assumes non-NULL string handling consistent with kernel helper expectations.

Study notes: The late “proxy” driver exists solely to trigger `amba_match()`/uevents in all-modular setups and avoid a chicken-and-egg autoload problem.

## `sources/bpf-next/drivers/amba/tegra-ahb.c`
Purpose: NVIDIA Tegra AHB tuning driver that programs arbitration, USB priority, and memory prefetch registers, and preserves them across suspend/resume.

Important symbols/configuration: Register offsets/macros cover arbitration, “gizmo” tuning, prefetch settings, and SMMU-init handshake. `tegra_ahb_gizmo[]` lists saved/restored registers. `tegra_ahb_enable_smmu()` is exported under `CONFIG_TEGRA_IOMMU_SMMU` and sets `AHB_ARBITRATION_XBAR_CTRL_SMMU_INIT_DONE`. `tegra_ahb_gizmo_init()` programs fast rearbitration, immediate service for USB paths, priority weights, and prefetch configs. `tegra_ahb_probe()` allocates state, corrects legacy DT base addresses ending in `0x4`, maps MMIO, and initializes hardware.

Dependencies: Platform driver model, OF matching (`nvidia,tegra30-ahb`, `nvidia,tegra20-ahb`), MMIO helpers, Tegra AHB/SMMU integration.

Integration role: SoC-level performance/configuration driver rather than a generic bus layer. It also exposes a synchronization point for Tegra SMMU bring-up.

Risks: The DT base-address workaround mutates the resource in place, which is practical but notable. Register programming is hardware-specific and assumes the predefined initialization values are safe for all matched compatibles.

Study notes: Suspend/resume simply snapshots/restores the listed register set; the runtime initialization logic is separate and not replayed on resume.

## `sources/bpf-next/drivers/android/Kconfig`
Purpose: Kconfig menu for Android Binder kernel support, binderfs, default binder device naming, and Binder allocator KUnit tests.

Important symbols/configuration: `ANDROID_BINDER_IPC` is the C Binder driver; `ANDROID_BINDER_IPC_RUST` is a mutually exclusive Rust implementation (`depends on RUST && MMU && !ANDROID_BINDER_IPC`). `ANDROID_BINDERFS` depends on the C Binder driver. `ANDROID_BINDER_DEVICES` is a string defaulting to `binder,hwbinder,vndbinder` and works with either C or Rust Binder. `ANDROID_BINDER_ALLOC_KUNIT_TEST` depends on C Binder + KUnit.

Dependencies: MMU for Binder, NET for the C Binder driver, RUST for the Rust Binder driver, and KUnit for allocator tests.

Integration role: Defines build-time feature matrix and indicates that binderfs and alloc tests are currently tied to the C implementation.

Risks: Mutual exclusion between C and Rust Binder is explicit; dependent options like binderfs cannot currently ride on the Rust driver path.

Study notes: The help text clarifies that `ANDROID_BINDER_DEVICES` configures initial binder device node names and therefore binder contexts.

## `sources/bpf-next/drivers/android/Makefile`
Purpose: Build rules for Android Binder-related code.

Important symbols/configuration: Adds `-I$(src)` for trace event includes. `binderfs.o` builds with `CONFIG_ANDROID_BINDERFS`. The C Binder stack is `binder.o binder_alloc.o binder_netlink.o` under `CONFIG_ANDROID_BINDER_IPC`. KUnit tests live under `tests/`. Rust Binder builds from the `binder/` subdirectory under `CONFIG_ANDROID_BINDER_IPC_RUST`.

Dependencies: Mirrors Kconfig split between C Binder, binderfs, tests, and Rust Binder.

Integration role: Shows that binderfs is built as a separate object atop the C Binder driver and that Rust Binder has its own subtree rather than sharing the C objects.

Risks: None here, but the object layout reinforces the implementation split and likely divergence between C and Rust feature coverage.

Study notes: The trace include flag is a reminder that Binder tracepoint headers are local to this directory.
