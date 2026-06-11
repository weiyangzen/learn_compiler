## `sources/bpf-next/drivers/mfd/omap-usb-host.c`
- Purpose: OMAP USB host core/MFD driver that owns the UHH block, parses platform/DT port configuration, manages clocks/runtime PM, and instantiates EHCI/OHCI child devices.
- Important symbols/config: `struct usbhs_hcd_omap` holds revision, mapped UHH base, port-count-derived clock arrays, and `usbhs_omap_platform_data`; `port_modes[]` maps DT `portN-mode` strings to `enum usbhs_omap_port_mode`; `OMAP_USBHS_REV1/REV2` switch register programming and default port counts.
- Dependencies: Linux platform/MFD/runtime-PM/clk/DT APIs, `usb-omap` platform data, and local TLL helpers from `omap-usb.h` (`omap_tll_init/enable/disable`).
- Integration role: `usbhs_omap_probe()` reads/creates pdata, initializes TLL, detects revision, acquires per-port clocks, programs `UHH_HOSTCONFIG`, then either `of_platform_populate()`s `ti,ehci-omap`/`ti,ohci-omap3` children or allocates legacy platform children manually.
- Risks: runtime PM calls ignore `pm_runtime_get_sync()` return values; `pm_runtime_disable()` on error paths does not visibly undo partial setup beyond devm cleanup; child creation depends on named resources (`ehci`, `ohci`, `*-irq`) being exact.
- Study notes: `omap_usbhs_rev1_hostconfig()` mostly controls ULPI bypass/connect bits for OMAP3, while `omap_usbhs_rev2_hostconfig()` encodes per-port TLL/HSIC mode fields for OMAP4+; init ordering matters because the driver is registered with `fs_initcall_sync()` specifically before EHCI/OHCI.

## `sources/bpf-next/drivers/mfd/omap-usb-tll.c`
- Purpose: companion TLL driver for OMAP USB host, owning the TLL register block and exported helpers used by the host core to configure/clock TLL channels.
- Important symbols/config: `struct usbtll_omap` stores mapped base and flexible `ch_clk[]`; `omap_usb_mode_needs_tll()` decides whether a port requires TLL; `ohci_omap3_fslsmode()` translates OHCI port-mode enums into `FSLSMODE` field values.
- Dependencies: platform driver + runtime PM + clk APIs, `usb-omap` pdata, and exported symbols consumed by `omap-usb-host.c`.
- Integration role: probe detects TLL revision to choose channel count, prepares per-channel clocks, and publishes a process-global `tll_dev`; `omap_tll_init()` programs shared/channel registers, while `omap_tll_enable()`/`omap_tll_disable()` gate per-channel clocks around host runtime resume/suspend.
- Risks: design is singleton/global via `tll_dev`, so it assumes one active TLL instance; `omap_tll_enable()` does `pm_runtime_get_sync()` but leaves the matching `put` to `omap_tll_disable()`, so caller pairing is critical; exported helpers do not propagate clock-enable failures back to callers.
- Study notes: HSIC setup intentionally reuses UTMI/TLL channel programming; the driver is registered with `fs_initcall()` so it is available before the USBHS core probes.

## `sources/bpf-next/drivers/mfd/omap-usb.h`
- Purpose: tiny private header exposing the TLL helper API to the OMAP USB host core.
- Important symbols/config: declarations for `omap_tll_init()`, `omap_tll_enable()`, and `omap_tll_disable()`.
- Dependencies: expects `struct usbhs_omap_platform_data` from `<linux/platform_data/usb-omap.h>`.
- Integration role: forms the only visible contract between `omap-usb-host.c` and `omap-usb-tll.c`.
- Risks: no local documentation on call ordering or PM expectations; those semantics live in the `.c` files.
- Study notes: this is a narrow ABI surface inside the driver directory rather than a public subsystem header.

## `sources/bpf-next/drivers/mfd/palmas.c`
- Purpose: core MFD driver for TI Palmas/TPS6591x PMIC families over I2C, handling multi-address regmaps, IRQ demux, pad mux setup, and child population.
- Important symbols/config: three `palmas_regmap_config[]` entries cover three client address spaces; `palmas_irqs[]` and `tps65917_irqs[]` plus matching `regmap_irq_chip`s describe family-specific interrupt layouts; `palmas_driver_data` selects features/IRQ chip by compatible.
- Dependencies: I2C, regmap, regmap-irq, OF, MFD core, Palmas header helpers like `palmas_update_bits()`.
- Integration role: `palmas_i2c_probe()` may synthesize platform data from DT, creates dummy I2C clients for additional slaves, initializes per-slave regmaps, sets interrupt polarity/clear-on-read, derives GPIO/PWM/LED mux state from PAD1/PAD2 registers, writes `POWER_CTRL`, and then either populates OF children or leaves non-DT users to other mechanisms.
- Risks: `palmas_power_off()` and global `palmas_dev` assume a single system power-controller instance; probe writes mux/power control registers early, so DT values directly affect pin function and shutdown behavior; error cleanup uses `regmap_del_irq_chip()` even on some no-IRQ paths, which relies on the core tolerating null/uninitialized state.
- Study notes: `palmas_ext_control_req_config()` is an exported helper that maps external requestor IDs into PMIC resource assignment bits and unmasks PREQ sources, so it is part of the cross-driver ABI for Palmas consumers.

## `sources/bpf-next/drivers/mfd/pf1550.c`
- Purpose: NXP PF1550 PMIC core/MFD driver that validates device identity, reads OTP configuration, builds nested regmap IRQ domains, and spawns regulator/onkey/charger children.
- Important symbols/config: separate `regmap_irq_chip`s for top-level category IRQs, regulator sub-IRQs, onkey sub-IRQs, and charger sub-IRQs; `pf1550_read_otp()` unlocks OTP access via three key registers then reads indirect address/data registers; child `mfd_cell`s carry IRQ resources.
- Dependencies: I2C/regmap/regmap-irq/MFD and PF1550 register definitions from `<linux/mfd/pf1550.h>`.
- Integration role: probe reads `PF1550_PMIC_REG_DEVICE_ID`, infers `dvs1_enable`/`dvs2_enable` from OTP bits, installs the top IRQ chip on the physical IRQ, then stacks category-specific IRQ chips on top-level virqs and passes the resulting IRQ domains to child devices.
- Risks: hardware assumptions are hard-coded into OTP reads and IRQ trigger flags (`IRQF_TRIGGER_FALLING`); if OTP access keys or register map differ across revisions, probe fails early; suspend/resume disables/enables the parent IRQ when wakeup is armed, so incorrect wakeup configuration could lose events.
- Study notes: this file is mostly integration glue; the notable ABI exported to children is via `struct pf1550_ddata` fields set during probe and the IRQ domains supplied through `devm_mfd_add_devices()`.

## `sources/bpf-next/drivers/mfd/qcom-pm8008.c`
- Purpose: Qualcomm PM8008 PMIC MFD driver over I2C with custom regmap-IRQ addressing and multi-address regmap attachment.
- Important symbols/config: per-peripheral base addresses (`PM8008_PERIPH_*`), `pm8008_irqs[]` using the `_IRQ` macro with per-IRQ type support metadata, `pm8008_get_irq_reg()` for mixed main/peripheral register addressing, and `pm8008_set_type_config()` for edge/level polarity programming.
- Dependencies: I2C, regmap, regmap-irq, GPIO descriptor API, IRQ-domain fwnode helpers, and OF/MFD core.
- Integration role: probe claims a second I2C address with a dummy device, attaches a secondary regmap, optionally toggles a reset GPIO, creates a dedicated IRQ-domain fwnode, installs the regmap IRQ chip, stores the IRQ domain as drvdata for the GPIO child, and registers regulator/temp-alarm/GPIO child devices.
- Risks: the driver depends on the second address being present at `addr + 1`; reset timing is effectively guessed (`usleep_range(1000, 2000)`); child IRQ numbering is coupled to the custom internal fwnode, so mismatched consumers will fail in non-obvious ways.
- Study notes: `regmap_attach_dev()` is the distinctive piece here, allowing one logical device to expose two register windows while keeping the primary regmap as the default one used for IRQ handling.

## `sources/bpf-next/drivers/mfd/qcom-pm8xxx.c`
- Purpose: core IRQ/MFD driver for older Qualcomm SSBI PMICs (`pm8058`, `pm8921`, `pm8821`) implemented as a platform device on top of an SSBI parent.
- Important symbols/config: `struct pm_irq_chip` owns regmap, custom IRQ domain, chip-specific handler/config bytes, and a flexible `config[]`; `pm8xxx_data` vs `pm8821_data` select different IRQ handlers and irq_chip implementations; SSBI register macros encode two very different interrupt controller layouts.
- Dependencies: platform driver, SSBI regmap ops (`ssbi_reg_read/write`), IRQ-domain core, OF child population.
- Integration role: probe builds a regmap over the parent SSBI bus, reads hardware revision registers, allocates an IRQ domain with one Linux IRQ per PMIC IRQ, installs a top-level IRQ handler, and populates OF children beneath the PMIC node.
- Risks: interrupt handling is completely custom and register-layout-sensitive; wrong compatible data gives the wrong demux path; all type/mask programming is maintained in software in `chip->config[]`, so mismatches between cached state and hardware can break wake/trigger behavior.
- Study notes: `pm8xxx_irq_set_type()` writes PMIC-specific config bytes rather than using regmap-irq; `pm8821` is handled separately because its interrupt topology is per-master/per-block rather than root/master/block selection like the older chips.

## `sources/bpf-next/drivers/mfd/qcom-spmi-pmic.c`
- Purpose: generic Qualcomm SPMI PMIC core that discovers PMIC revision/subtype information and populates child devices for many PMIC compatibles.
- Important symbols/config: `struct qcom_spmi_dev` stores `num_usids` and cached `struct qcom_spmi_pmic`; `pmic_spmi_id_table[]` maps compatibles to 1- or 2-USID PMIC layouts; revision registers are `PMIC_REV2/3/4`, `PMIC_TYPE`, `PMIC_SUBTYPE`, optionally `PMIC_FAB_ID`.
- Dependencies: SPMI, regmap over SPMI-ext, OF platform population, and the public consumer header `<soc/qcom/qcom-spmi-pmic.h>`.
- Integration role: the base USID reads and caches revision info; secondary USIDs locate the base sibling device via DT `reg` values and copy its cached PMIC metadata; `qcom_pmic_get()` exposes that cached identity to child function drivers.
- Risks: multi-USID discovery depends on DT sibling ordering and registration timing, so secondary functions can legitimately defer probe; only 1- or 2-USID devices are supported by the helper logic; a wrong compatible makes the exported PMIC identity misleading.
- Study notes: `qcom_pmic_get()` is the main ABI here; it validates that a consumer really sits under a matching PMIC parent and returns the cached revision structure instead of rereading hardware.

## `sources/bpf-next/drivers/mfd/qcom_rpm.c`
- Purpose: Qualcomm RPM core driver exposing the shared memory/IPC protocol used to request power-resource state changes and populate RPM-backed child devices.
- Important symbols/config: `struct qcom_rpm_resource` maps logical resource IDs to target/status/select IDs and payload sizes; `struct qcom_rpm_data` captures per-SoC firmware version plus request/ack register layout; several large static tables define resource maps for specific SoCs shown here.
- Dependencies: platform driver, MMIO, syscon/regmap for IPC doorbells, clk API for optional message RAM clock, DT child population, and public header `<linux/mfd/qcom_rpm.h>`.
- Integration role: probe validates firmware version from shared status registers, maps status/control/request windows out of one MMIO resource, resolves an IPC syscon phandle plus offset/bit, installs `ack`, `err`, and `wakeup` IRQs, and populates OF child devices.
- Risks: `qcom_rpm_write()` is synchronous and serializes all requests behind one mutex/completion, so a lost ACK or firmware mismatch stalls callers until timeout; `ack_status` only distinguishes timeout vs rejected bit, not richer failure causes; resource size mismatches are fatal via `WARN_ON`.
- Study notes: `qcom_rpm_write()` is the exported API of interest; it writes payload words to request RAM, sets one select bit, rings the IPC bit, and waits for `qcom_rpm_ack_interrupt()` to clear/selectively complete.

## `sources/bpf-next/drivers/mfd/qnap-mcu.c`
- Purpose: serdev-based core driver for QNAP NAS MCU firmware, providing a simple command/reply transport, system poweroff hook, and MFD child creation.
- Important symbols/config: fixed command/reply sizing constants, `struct qnap_mcu_reply` for one in-flight response, XOR checksum helpers, `qnap_mcu_exec()`/`qnap_mcu_exec_with_ack()` exported transport APIs, and per-model `qnap_mcu_variant` data (baud, drive count, fan PWM limits, USB LED support).
- Dependencies: serdev, sys-off framework, MFD core, OF matching, and public header `<linux/mfd/qnap-mcu.h>`.
- Integration role: probe opens/configures the UART, queries firmware version with `%V`, registers a `SYS_OFF_MODE_POWER_OFF_PREPARE` callback that sends `@C0`, attaches variant data as platform data to four child devices, and adds those children with `devm_mfd_add_devices()`.
- Risks: `qnap_mcu_cells[]` is global mutable state updated in probe, so concurrent instances would race and overwrite per-variant platform data; the receive path supports only one expected reply at a time under `bus_lock`; transport treats special 2-byte `@8`/`@9` payloads as MCU error frames.
- Study notes: unlike more complex framed protocols, this one only appends an XOR checksum byte to raw command bytes and waits up to 500 ms for a fixed-length reply including checksum.

## `sources/bpf-next/drivers/mfd/rave-sp.c`
- Purpose: serdev MFD core for Zodiac RAVE supervisory processor, implementing a framed/escaped UART protocol with per-variant command translation and checksum handling.
- Important symbols/config: framing bytes `STX/ETX/DLE`; `struct rave_sp_deframer` for stream reassembly; `struct rave_sp_reply` keyed by reply code and ACK ID; variant tables select checksum algorithm (`8b2c` or CCITT) and command translation/status retrieval behavior.
- Dependencies: serdev, notifier chains, OF platform population, CRC helpers, and public header `<linux/mfd/rave-sp.h>`.
- Integration role: probe reads `current-speed`, opens/configures the UART, fetches firmware/bootloader status through variant hooks, exposes event notification registration via `devm_rave_sp_register_event_notifier()`, and populates OF child devices.
- Risks: `rave_sp_exec()` ignores the return value of `rave_sp_write()`, so immediate transmit failures only surface as timeout; only one outstanding command is supported via `sp->reply`; malformed framing resets the deframer aggressively, potentially dropping the current and immediately following frame.
- Study notes: event vs reply routing is derived from the top nibble (`RAVE_SP_EVNT_BASE`); ACK code derivation is protocol-specific and not a simple universal offset, hence `rave_sp_reply_code()` and variant `translate()` hooks.

## `sources/bpf-next/drivers/mfd/rc5t583-irq.c`
- Purpose: interrupt-controller companion for the Ricoh RC5T583 PMIC, translating PMIC interrupt status/mask registers into nested Linux IRQs.
- Important symbols/config: register address arrays (`irq_en_add`, `irq_mon_add`, `irq_clr_add`, `gpedge_add`), per-IRQ metadata table `rc5t583_irqs[]`, and `rc5t583_irq_chip` implementing mask/unmask/type/wake/bus-lock hooks.
- Dependencies: RC5T583 core helpers such as `rc5t583_read/write()` and struct fields from `<linux/mfd/rc5t583.h>`, plus nested IRQ support.
- Integration role: `rc5t583_irq_init()` zeros mask/edge registers, clears latched interrupts, attaches this irq_chip to a contiguous `irq_base` range, and requests a threaded parent IRQ; handler reads master status, pulls per-group status, clears latch registers, merges GPIO rise/fall groups, and invokes `handle_nested_irq()` for enabled children.
- Risks: `group_irq_en` usage is hard to reason about from this file alone because mask/unmask index it with `grp_index` while dispatch indexes with `master_bit`; that deserves cross-checking against the struct definition; only GPIO IRQs support edge configuration here, everything else rejects `irq_set_type()`.
- Study notes: RTC status bits are remapped into a different bit layout before dispatch, which is easy to miss if debugging only raw hardware registers.

## `sources/bpf-next/drivers/mfd/rc5t583.c`
- Purpose: core MFD/I2C driver for the RC5T583 PMIC, handling regmap setup, external power-request/deepsleep control, optional IRQ initialization, and child registration.
- Important symbols/config: `deepsleep_data[]` maps rails to sleep-sequence registers/bit positions; `rc5t583_ext_power_req_config()` is the exported helper for configuring external power request behavior; `volatile_reg()` chooses a regcache policy biased toward caching GPIO/sleep/regulator configuration.
- Dependencies: I2C, regmap, MFD core, RC5T583 header helpers, and the IRQ companion file.
- Integration role: probe requires platform data, initializes regmap, clears ON/OFF and sleep-sequence state via `rc5t583_clear_ext_power_req()`, optionally sets up interrupts with `rc5t583_irq_init()`, and adds GPIO/regulator/RTC/key children.
- Risks: driver is non-DT and hard-requires platform data; probe force-clears sleep/power-request programming, so firmware/bootloader state is not preserved; `__rc5t583_set_ext_pwrreq1_control()` special-cases LDO4 with a write to `RICOH_SWCTL_REG`, which is a hardware quirk consumers must understand.
- Study notes: the external power request API distinguishes two mutually exclusive control paths (`PWRREQ1` vs `PWRREQ2`) and encodes sleep slot numbers directly into the PMIC’s sleep-sequence registers.

## `sources/bpf-next/drivers/mfd/rdc321x-southbridge.c`
- Purpose: simple PCI MFD driver for the RDC321x southbridge that exposes watchdog and GPIO children.
- Important symbols/config: static `rdc321x_wdt_resource[]` and `rdc321x_gpio_resources[]` describe IO-port windows; `rdc321x_gpio_pdata` carries `max_gpios`; both platform-data structs receive a backpointer to the owning `pci_dev`.
- Dependencies: PCI core, MFD core, and child headers from `<linux/mfd/rdc321x.h>`.
- Integration role: probe enables the PCI device, records `pdev` into watchdog/GPIO platform data, and registers two child devices with fixed IO resources.
- Risks: platform data objects are static globals, so multiple devices would share mutable state; the driver assumes fixed legacy IO port locations from header macros rather than discovering BARs dynamically.
- Study notes: this is minimal glue only; the interesting device-specific logic lives in the child watchdog/GPIO drivers.

## `sources/bpf-next/drivers/mfd/retu-mfd.c`
- Purpose: legacy Nokia Retu/Tahvo MFD driver using custom SMBus-word regmap access, regmap-irq, and child device creation.
- Important symbols/config: `retu_data[]` selects chip name, companion name, IRQ chip, and child list based on I2C address 1 vs 2; exported helpers `retu_read()`/`retu_write()` serialize register access with a mutex; separate regmap-irq chips are defined for Retu power-button IRQ and Tahvo VBUS IRQ.
- Dependencies: I2C SMBus, regmap with custom `regmap_bus`, MFD core, regmap-irq, and public `<linux/mfd/retu.h>`.
- Integration role: probe derives device personality from I2C address, reads ASIC revision, masks interrupts, adds the regmap IRQ chip, registers children, and optionally installs a global `pm_power_off` handler for the base Retu device.
- Risks: `retu_power_off()` intentionally never returns after expiring the watchdog, leaving the trailing mutex unlock unreachable; chip selection by I2C address is rigid; only one Retu instance can own global poweroff.
- Study notes: the regmap bus is noteworthy because each logical register read/write is implemented with `i2c_smbus_read_word_data()` / `write_word_data()`, and the driver keeps values in native-endian 16-bit regmap format.

## `sources/bpf-next/drivers/mfd/rk8xx-core.c`
- Purpose: shared MFD core for multiple Rockchip PMICs (`RK801/805/806/808/816/817/818/809`), centralizing pre-init register programming, IRQ-chip setup, child lists, and system power/restart hooks.
- Important symbols/config: per-variant child `mfd_cell` arrays, per-variant `rk808_reg_data` pre-init tables, and multiple `regmap_irq_chip` descriptions reflecting different interrupt layouts; exported helpers are `rk8xx_probe()`, `rk8xx_shutdown()`, `rk8xx_suspend()`, and `rk8xx_resume()`.
- Dependencies: regmap, regmap-irq, MFD core, sys-off handlers, and many register/IRQ macros from `<linux/mfd/rk808.h>`.
- Integration role: `rk8xx_probe()` selects variant-specific IRQ chip, pre-init sequence, and children; requires a parent IRQ; installs regmap IRQ support, applies all pre-init writes, registers children using the IRQ domain, and optionally installs poweroff/restart sys-off handlers for boards declaring PMIC power control.
- Risks: the pre-init tables contain many hard-coded magic values, especially for RK817 codec setup, so variant mismatch is dangerous; poweroff/restart behavior is variant-specific and silently unsupported on others; `RK806` reset-mode programming depends on a DT property interpreted directly through `FIELD_PREP`.
- Study notes: this file is the architectural center of the RK8xx family; bus-specific frontends only need to supply a regmap, variant ID, and IRQ before calling `rk8xx_probe()`.

## `sources/bpf-next/drivers/mfd/rk8xx-i2c.c`
- Purpose: I2C transport frontend for the RK8xx family, pairing OF compatibles with variant IDs and regmap cache/volatility policies before handing control to `rk8xx_probe()`.
- Important symbols/config: per-variant `regmap_config`s and volatility callbacks (`rk801_is_volatile_reg`, `rk806_is_volatile_reg`, etc.); `struct rk8xx_i2c_platform_data` couples regmap config to a variant ID; OF match data selects the right bundle.
- Dependencies: I2C, regmap, OF matching, and exported core helpers from `rk8xx-core.c`.
- Integration role: probe gets match data, creates the regmap with the chosen configuration, and calls `rk8xx_probe()` with `client->irq`; shutdown and PM callbacks delegate to `rk8xx_shutdown()/suspend()/resume()`.
- Risks: regcache policy differs materially by variant, including `REGCACHE_NONE` for RK817/RK809, so a bad compatible can create subtle stale-register or performance issues; no non-OF fallback is visible here.
- Study notes: the main value of this file is the regmap modeling, especially which register ranges are treated as volatile for RTC, charger, gas-gauge, interrupt, and enable/status registers.

## `sources/bpf-next/drivers/mfd/rk8xx-spi.c`
- Purpose: SPI transport frontend for RK806 only, implementing the RK806 wire protocol and then reusing the common RK8xx core.
- Important symbols/config: custom bus helpers `rk806_spi_bus_write()` and `rk806_spi_bus_read()` emit a command byte with encoded transfer length and CRC-disable bit; SPI regmap uses 16-bit register addresses and a volatility table for enable/interrupt ranges.
- Dependencies: SPI core, regmap custom bus API, and `rk8xx_probe()` from the shared core.
- Integration role: probe creates a custom regmap over SPI and invokes `rk8xx_probe(&spi->dev, RK806_ID, spi->irq, regmap)`.
- Risks: only value sizes up to `RK806_CMD_LEN_MSK + 1` are allowed by the transport; CRC is explicitly disabled in command encoding; this frontend supports only RK806, so using it with another compatible would misprogram the bus.
- Study notes: unlike the I2C frontend, the transport protocol itself is the interesting part here, especially the split between the command byte and the subsequent address/value transfer.

## `sources/bpf-next/drivers/mfd/rn5t618.c`
- Purpose: MFD/I2C driver for Ricoh RN5T567/RN5T618/RC5T619 PMICs, with variant-based child sets, optional IRQ support, and shutdown/restart integration.
- Important symbols/config: `rn5t618_cells[]` vs `rc5t619_cells[]` choose child functions; `rn5t618_volatile_reg()` marks ADC/RTC/charger/status registers uncached; only `RC5T619` currently has a defined regmap-irq chip (`rc5t619_irq_chip`).
- Dependencies: I2C, regmap, regmap-irq, MFD core, restart notifier API, OF match data, and PM hooks.
- Integration role: probe creates the regmap, registers variant-specific child devices, optionally claims `pm_power_off` if DT marks it as system power controller, registers a restart handler that triggers PMIC repower, and finally initializes IRQ support if available.
- Risks: `rn5t618_pm_power_off` and restart handler are global, so the code assumes a single authoritative device; shutdown/restart paths bypass regmap and use raw SMBus byte ops against the saved `i2c_client`; non-`RC5T619` variants log that IRQ support is absent.
- Study notes: `rn5t618_trigger_poweroff_sequence()` is the key hardware sequence: clear/set repower policy in `REPCNT`, then set `SWPWROFF` in `SLPCNT`; restart is implemented as “poweroff with repower enabled,” plus a 1 ms delay to let the PMIC latch it.
