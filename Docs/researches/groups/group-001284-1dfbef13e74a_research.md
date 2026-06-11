## `sources/bpf-next/drivers/edac/xgene_edac.c`
- Purpose: monolithic EDAC platform driver for APM X-Gene SoCs. It manages four error domains under one parent context: memory controllers (`mcus`), PMD/L1-L2 CPU cache blocks (`pmds`), L3 cache blocks (`l3s`), and SoC/IO bus errors (`socs`).
- Important symbols: `struct xgene_edac` holds shared regmaps, top-level PCP CSR, debugfs root, child lists, and MCU registration masks; `xgene_edac_mc_check()`, `xgene_edac_pmd_check()`, `xgene_edac_l3_check()`, and `xgene_edac_soc_check()` are the core poll/IRQ handlers. Probe walks DT child compatibles like `apm,xgene-edac-mc`, `-pmd[-v2]`, `-l3[-v2]`, `-soc[-v1]`.
- Integration/deps: uses Linux EDAC core (`edac_mc_*`, `edac_device_*`), `syscon` regmaps for CSW/MCB/eFuse/RB, direct MMIO for block CSRs, DT child nodes/resources, optional debugfs injection under `CONFIG_EDAC_DEBUG`, and either polling (`edac_check`) or shared IRQ mode (`xgene_edac_isr`).
- Risks/study notes: MCU IRQ masking is carefully coordinated with `mc_active_mask`/`mc_registered_mask` to avoid uncleared top-level interrupts before all active MCUs register. Child add failures in probe are ignored, so the driver can come up partially without surfacing aggregate failure. `xgene_edac_l3_remove()` and `xgene_edac_soc_remove()` call `edac_device_del_device()` with `l3->edac->dev` / `soc->edac->dev` rather than the per-EDAC device pointer, which is suspicious relative to the add path and worth verifying in-tree against EDAC API expectations.

## `sources/bpf-next/drivers/edac/zynqmp_edac.c`
- Purpose: EDAC device driver for ZynqMP on-chip memory (OCM) ECC. It reports CE/UE interrupts, exposes debugfs-based fault injection, and registers as a single EDAC device named `zynqmp_ocm`.
- Important symbols: `struct edac_priv` stores MMIO base, accumulated stats, formatted message buffer, and debug-only injection settings; `get_error_info()` reads CE/UE fault address/data registers and clears status; `handle_error()` converts `ecc_status` into `edac_device_handle_ce/ue()` calls; `intr_handler()` is the sole runtime path.
- Integration/deps: platform MMIO resource, one IRQ, EDAC core device API, DT match `xlnx,zynqmp-ocmc-1.0`, and optional debugfs files `inject_fault_count`, `inject_ue_bitpos`, `inject_ce_bitpos`.
- Risks/study notes: `get_error_info()` uses `if ... else if`, so simultaneous CE and UE bits would only process one side per interrupt read. `inject_ue_write()` uses `char buf[6]` and then writes `buf[len] = '\0'`; when `len == 6` this is out-of-bounds, and the tiny buffer also truncates realistic `"<n>,<n>"` input easily. The driver only uses IRQ mode; there is no polling fallback in the visible code.

## `sources/bpf-next/drivers/eisa/Kconfig`
- Purpose: Kconfig surface for the EISA subsystem and its bridge/root variants.
- Important config: `EISA` gates the subsystem; `EISA_VLB_PRIMING` enables x86-only VLB wake-up behavior for cards masquerading as EISA; `EISA_PCI_EISA` enables generic PCI-to-EISA bridge discovery; `EISA_VIRTUAL_ROOT` creates a synthetic root device on x86-only systems without PCI; `EISA_NAMES` builds the device-name database.
- Integration/study notes: the help text documents the intended topology split between real PCI/EISA bridges and the virtual fallback root. `EISA_NAMES` trades a larger image for better sysfs readability, and the comment explicitly warns `EISA_VIRTUAL_ROOT` is unsafe off x86.

## `sources/bpf-next/drivers/eisa/Makefile`
- Purpose: build rules for the EISA core, bridge, virtual root, and generated name database.
- Important symbols/config: `always-$(CONFIG_EISA) += devlist.h` forces generation; `obj-$(CONFIG_EISA)` builds `eisa-bus.o`; `obj-${CONFIG_EISA_PCI_EISA}` and `obj-${CONFIG_EISA_VIRTUAL_ROOT}` add the bridge/root helpers.
- Integration/deps: `devlist.h` is generated from `eisa.ids` with a `sed` transform into `EISA_DEVINFO(...)` entries and included by `eisa-bus.c`.
- Risks/study notes: `virtual_root.o` is intentionally linked last because initialization order matters for root registration arbitration.

## `sources/bpf-next/drivers/eisa/eisa-bus.c`
- Purpose: core EISA bus implementation: bus registration, slot probing, resource reservation, sysfs attributes, modalias generation, and driver matching.
- Important symbols: `eisa_bus_type`, `eisa_driver_register()/unregister()`, `eisa_root_register()`, `eisa_probe()`, `eisa_init_device()`, and `decode_eisa_sig()`. The generated `eisa_table[]` populates human-readable names when `CONFIG_EISA_NAMES` is set.
- Integration/deps: depends on low-level port I/O (`inb/outb`), EISA root descriptors supplied by `pci_eisa.c` or `virtual_root.c`, sysfs files `signature`, `enabled`, `modalias`, and module parameters `enable_dev[]` / `disable_dev[]` for forced slot state overrides.
- Risks/study notes: slot 0 is special-cased as the mainboard and only gets one tiny resource window. Probe is init-time only and tolerant of missing/disabled cards. `decode_eisa_sig()` uses a static buffer and x86-only VLB priming side effects, so it is intentionally simple/non-reentrant. Resource ownership is manually unwound on failures, so this file is worth reading together with root registration paths.

## `sources/bpf-next/drivers/eisa/pci_eisa.c`
- Purpose: minimal early-init bridge driver that turns any PCI class `PCI_CLASS_BRIDGE_EISA` device into an `eisa_root_device`.
- Important symbols: `pci_eisa_root` singleton, `pci_eisa_init()`, and `pci_eisa_init_early()` registered with `subsys_initcall_sync`.
- Integration/deps: walks PCI devices, enables the bridge, reuses the first I/O resource from the parent PCI bus as the EISA aperture, then calls `eisa_root_register()`.
- Risks/study notes: only one static `pci_eisa_root` exists, so multiple bridges would overwrite shared state. Errors use `-1` in some paths instead of a specific errno. The early init ordering comment is important: EISA must register before PnP resource consumers claim the bus.

## `sources/bpf-next/drivers/eisa/virtual_root.c`
- Purpose: fallback synthetic EISA root for systems without a discoverable hardware bridge.
- Important symbols: `eisa_root_dev` platform device, `eisa_bus_root`, module param `force_probe`, and `virtual_eisa_root_init()` via `device_initcall`.
- Integration/deps: registers a platform device, points the root resource at global `ioport_resource`, and then calls `eisa_root_register()`. `force_probe` defaults to 1 when VLB priming is enabled, otherwise 0.
- Risks/study notes: if a real bridge registered first, this silently unregisters itself and returns failure. The code assumes x86-style legacy I/O topology; that matches the Kconfig restriction.

## `sources/bpf-next/drivers/extcon/Kconfig`
- Purpose: top-level extcon menu and per-driver config switches.
- Important config: `EXTCON` builds the class core; each concrete driver adds platform-specific dependencies such as `I2C`, `GPIOLIB`, PMIC/MFD providers, `USB_ROLE_SWITCH`, `TYPEC`, `POWER_SUPPLY`, or `ACPI`.
- Integration/study notes: this file shows the subsystem split clearly: generic helpers (`ADC_JACK`, `GPIO`, `USB_GPIO`) versus PMIC/MUIC/type-C detector drivers. Some entries intentionally permit `COMPILE_TEST` to keep build coverage on non-native architectures.

## `sources/bpf-next/drivers/extcon/Makefile`
- Purpose: object list for the extcon core and all enabled extcon providers.
- Important symbols/config: `extcon-core.o` is composed from `extcon.o` and `devres.o`; each driver object is gated by its Kconfig symbol.
- Integration/study notes: this is the glue showing `devres.c` as part of the core rather than a separate module and confirming which files in this subset compile directly into extcon support.

## `sources/bpf-next/drivers/extcon/devres.c`
- Purpose: device-managed wrappers around extcon allocation, registration, and notifier lifecycle.
- Important symbols: `devm_extcon_dev_allocate/free/register/unregister()`, `devm_extcon_register_notifier()`, and `_all()` variants. These store teardown callbacks in generic devres records.
- Integration/deps: thin wrapper layer over `extcon_dev_allocate/register/free` and `extcon_register_notifier[_all]`.
- Risks/study notes: `devm_extcon_unregister_notifier()` and `_all()` call `devres_release()` with `devm_extcon_dev_match`, which matches only on `edev` and interprets the resource blob as `struct extcon_dev **` even though notifier resources are `struct extcon_dev_notifier_devres`. That works only because `edev` is the first field and ignores `id`/`nb`, so selective unregister correctness is fragile.

## `sources/bpf-next/drivers/extcon/extcon-adc-jack.c`
- Purpose: platform driver that maps ADC ranges to extcon cable states.
- Important symbols: `struct adc_jack_data`, `adc_jack_handler()` for ADC sampling and state updates, IRQ thread `adc_jack_irq_thread()`, and platform-data-driven `adc_jack_probe()`.
- Integration/deps: requires platform data (`struct adc_jack_pdata`), an IIO channel, one IRQ, and extcon managed allocation/registration. Wake support is optional via platform data.
- Risks/study notes: state handling is one-way for matched ranges: when a new range matches, it sets that cable true and returns without clearing previously asserted cable IDs, so stale states can persist across transitions. Probe is platform-data-centric; no DT/property parsing is visible here. IRQ acquisition collapses all negative returns into `-ENODEV`.

## `sources/bpf-next/drivers/extcon/extcon-axp288.c`
- Purpose: AXP288 PMIC extcon/BC1.2 charger detection driver with optional USB role-switch control on Intel Cherry Trail systems.
- Important symbols: `struct axp288_extcon_info`, `axp288_handle_chrg_det_event()` for BC1.2 result decoding, `axp288_usb_role_work()` for host/device/none muxing, and `axp288_extcon_enable()` to start charger detection logic.
- Integration/deps: parent `axp20x` MFD/regmap IRQ domain, `iosf_mbi` punit I2C arbitration, extcon, optional `usb_role_switch`, optional `INT3496` extcon notifier, and four PMIC IRQ lines.
- Risks/study notes: role switching is intentionally colocated here because BC1.2 detection depends on correct mux state. Unknown or failed charger detection falls back to SDP. Extcon state transitions clear `previous_cable` before setting the new one; the code assumes that only one cable type is active at once.

## `sources/bpf-next/drivers/extcon/extcon-fsa9480.c`
- Purpose: extcon driver for the FSA9480-family micro-USB accessory switch/detector.
- Important symbols: register map constants for DEV_T1/DEV_T2, `cable_types[]` which maps chip device bits to extcon bitsets, `fsa9480_detect_dev()` which diffs old/new device bitmaps, and `fsa9480_irq_handler()`.
- Integration/deps: I2C + regmap, one IRQ, extcon core, DT compatibles `fcs,fsa9480`, `fcs,fsa880`, `ti,tsu6111`.
- Risks/study notes: cable reporting is multi-state and diff-based, so detach/attach ordering is explicit. The driver logs every DEV_T1/DEV_T2 read at `dev_info`, which may be noisy on frequent attach churn. The regmap volatile callback only marks `INT1_MASK` volatile; if caching is enabled elsewhere, other status registers deserve scrutiny.

## `sources/bpf-next/drivers/extcon/extcon-gpio.c`
- Purpose: simplest GPIO-backed extcon provider for a single connector state.
- Important symbols: `struct gpio_extcon_data`, delayed work `gpio_extcon_work()`, and `gpio_irq_handler()` which debounces via queued work.
- Integration/deps: GPIO descriptor named `"extcon"`, its derived IRQ, extcon managed allocation/registration, and power-efficient workqueues.
- Risks/study notes: visible code never populates `extcon_id`, `debounce`, or `check_on_resume` from firmware/platform data. `devm_extcon_dev_allocate(dev, &data->extcon_id)` passes a pointer to a single integer as the supported-cable array, so correctness depends on struct layout rather than an explicit `EXTCON_NONE`-terminated list. That and the dead `if (data->extcon_id > EXTCON_NONE)` check make this file worth validating against its bindings/users.

## `sources/bpf-next/drivers/extcon/extcon-intel-cht-wc.c`
- Purpose: Cherry Trail Whiskey Cove PMIC extcon/charger-detect driver with USB role-switch, optional VBUS boost control, and exported `power_supply` charger-type reporting.
- Important symbols: `struct cht_wc_extcon_data`, `cht_wc_extcon_pwrsrc_event()` as the main state machine, `cht_wc_extcon_get_charger()` with up-to-800ms polling of PMIC charger detection, and board-model-specific probe branches using `pmic->cht_wc_model`.
- Integration/deps: parent Intel PMIC regmap, extcon, optional `usb_role_switch`, optional VBUS regulator, and power-supply registration for some models.
- Risks/study notes: the driver only meaningfully reports charger types after SW control is taken over and PHY muxing is managed carefully. It mixes generic PMIC logic with explicit board quirks, so behavior is model-dependent by design. If charger detection fails or times out, it intentionally degrades to SDP.

## `sources/bpf-next/drivers/extcon/extcon-intel-int3496.c`
- Purpose: ACPI GPIO-driven USB ID extcon helper for Intel `INT3496` devices, plus optional USB mux / VBUS enable toggling.
- Important symbols: `struct int3496_data`, ACPI GPIO mappings for `id`, `vbus`, and `mux`, delayed worker `int3496_do_usb_id()`, and threaded IRQ debounce via `DEBOUNCE_TIME`.
- Integration/deps: ACPI companion support, GPIO descriptors, optional VBUS regulator fallback, extcon state publication for `EXTCON_USB_HOST`, and a platform driver named `intel-int3496`.
- Risks/study notes: it only exposes host-vs-not-host state; there is no separate device-mode extcon signal. VBUS/mux handling is done by changing GPIO direction/output live, which assumes platform GPIO wiring matches the expected semantics.

## `sources/bpf-next/drivers/extcon/extcon-intel-mrfld.c`
- Purpose: Basin Cove PMIC extcon driver focused on USB ID / host-role detection.
- Important symbols: `struct mrfld_extcon_data`, `mrfld_extcon_get_id()` which compensates for PMIC A0/B0 polarity differences, `mrfld_extcon_role_detect()`, and IRQ-driven status-diff logic in `mrfld_extcon_cable_detect()`.
- Integration/deps: parent Intel PMIC regmap, extcon, shared IRQ, and registers from `intel_soc_pmic_mrfld.h`.
- Risks/study notes: despite the supported-cable list including many charger types, visible runtime logic only sets `EXTCON_USB_HOST`; charger classification is not implemented here. Probe also reads `BCOVE_SCHGRIRQ1` without checking the return value in the final cache-sync step.

## `sources/bpf-next/drivers/extcon/extcon-intel.h`
- Purpose: tiny shared header defining Intel-specific USB ID / RID classifications for the Intel extcon drivers.
- Important symbols: `enum extcon_intel_usb_id` with `INTEL_USB_ID_GND`, `INTEL_USB_ID_FLOAT`, and RID A/B/C values.
- Integration/study notes: this is the minimal ABI between the CHT WC and Merrifield drivers and whatever interprets their USB-ID states.

## `sources/bpf-next/drivers/extcon/extcon-lc824206xa.c`
- Purpose: extcon + power-supply driver for the LC824206XA micro-USB switch using reverse-engineered register meanings.
- Important symbols: `struct lc824206xa_data`, `lc824206xa_work()` as the central state machine, `lc824206xa_charger_detect()` for charger-type refinement, and the `power_supply` `lc824206xa-charger-detect` exporting `ONLINE`, `USB_TYPE`, and `CURRENT_MAX`.
- Integration/deps: raw SMBus byte access, one IRQ, extcon states for host/charger/fast-charge modes, a required VBUS regulator, and an optional property `onnn,enable-miclr-for-dcp`.
- Risks/study notes: there is no remove callback and the work item is plain `INIT_WORK`, not devm-managed, so detach/unbind lifetime needs scrutiny. The driver treats some DCP cases as audio/mic-lane fast-charge routing, which is board-specific behavior hidden behind the property flag.

## `sources/bpf-next/drivers/extcon/extcon-max14526.c`
- Purpose: extcon driver for the MAX14526 MUIC, classifying USB, host/OTG, charger, and MHL-style states from MUIC interrupt status.
- Important symbols: `struct max14526_data`, `max14526_ap_usb_mode()` to initialize switch paths, `max14526_interrupt()` to map raw MUIC states to extcon cable IDs, and small regmap-field abstractions for device ID and DP/DM path bits.
- Integration/deps: I2C regmap, shared threaded IRQ, extcon managed lifecycle, DT compatible `maxim,max14526`.
- Risks/study notes: probe has two visible correctness issues. The vendor-ID mismatch path calls `dev_err_probe()` but does not return, so unsupported chips would continue probing. The extcon allocation error path passes `IS_ERR(priv->edev)` to `dev_err_probe()` instead of `PTR_ERR(priv->edev)`, so the errno is wrong and effectively boolean.

## `sources/bpf-next/drivers/extcon/extcon-max14577.c`
- Purpose: MUIC/extcon driver for MAX14577 and MAX77836 accessories and chargers, with support for jig cables and charger-type specific extcon states.
- Important symbols: `struct max14577_muic_info`, per-chip IRQ tables plus `max14577_parse_irq()` / `max77836_parse_irq()`, `max14577_muic_adc_handler()` and `_chg_handler()`, and hardware path programming via `max14577_muic_set_path()`.
- Integration/deps: parent MAX14577 MFD regmap + regmap IRQ domain, extcon, workqueues, delayed initial detection, and DT/platform-device IDs for both chip variants.
- Risks/study notes: initial accessory detection is deferred by `DELAY_MS_DEFAULT` = 17000 ms, which is unusually long and probably chosen for board bring-up timing. `irq_work` is devm-managed, but `wq_detcable` is plain `INIT_DELAYED_WORK` with no visible remove/cancel path. Accessory coverage is intentionally incomplete; many ADC codes log “isn't used” and return `-EAGAIN`.

## `sources/bpf-next/drivers/extcon/extcon-max3355.c`
- Purpose: very small GPIO-backed driver for MAX3355 USB OTG role detection.
- Important symbols: `struct max3355_data`, cable list `{ EXTCON_USB, EXTCON_USB_HOST }`, and `max3355_id_irq()` which infers role from the ID pin.
- Integration/deps: two GPIOs (`id`, `maxim,shdn`), one IRQ derived from the ID GPIO, extcon managed lifecycle, and DT compatible `maxim,max3355`.
- Risks/study notes: the hardware only signals host-cable presence, so the driver synthesizes the opposite peripheral state on detach/attach transitions. That is pragmatic but means `EXTCON_USB` here is inferred, not directly sensed.

## `sources/bpf-next/drivers/extcon/extcon-max77693.c`
- Purpose: feature-rich MUIC/extcon driver for MAX77693, including docks, MHL, jig modes, charger classes, and dock button input events.
- Important symbols: `struct max77693_muic_info`, `muic_irqs[]`, `max77693_muic_adc_handler()` / `_chg_handler()`, the special `ADC_GND` sub-decoder that combines ADC/VBVOLT/ADCLOW/ADC1K bits, and `dock` input device registration for media keys.
- Integration/deps: MAX77693 parent device and MUIC regmap/regmap IRQ domain, extcon, input subsystem, optional platform init register tables, and delayed initial detection after boot.
- Risks/study notes: this is the densest state machine in the subset and mixes transport role routing with dock UX. Like the MAX14577 driver, it uses plain delayed work (`wq_detcable`) without a visible remove/cancel path. Many behaviors depend on platform data overrides for initial MUIC register writes and USB/UART path defaults.
