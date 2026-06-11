## `sources/bpf-next/drivers/extcon/extcon-max77843.c`
Purpose: platform extcon driver for Maxim MAX77843 MUIC, translating MUIC ADC/charger/ground-detect state into extcon events and MUIC/charger register programming.

Important symbols/configuration:
- `struct max77843_muic_info` holds cached status bytes, previous cable classifications, IRQ work flags, delayed boot-time detection work, and shared `max77693_dev` regmaps.
- `max77843_extcon_cable[]` exposes USB, host, multiple charger classes, MHL, dock, and jig.
- `max77843_muic_regmap_config`, `max77843_muic_irq[]`, and `max77843_muic_irq_chip` build a regmap-backed IRQ domain on MUIC INT1-INT3.
- `max77843_muic_get_cable_type()` is the main decoder. It uses cached `STATUS1/2` bits plus remembered previous state to distinguish attach vs detach and to synthesize combined GND types (`USB_HOST`, `MHL`, with/without VBUS).
- `max77843_muic_set_path()` programs `CONTROL1/2` to switch MUIC routing and low-power/cpen behavior; `nobccomp` disables BC1.2 auto behavior for dock cases.
- `max77843_charger_set_otg_vbus()` toggles charger OTG boost on host attach.

Dependencies/integration:
- Depends on parent MFD plumbing from `max77693-common.h`/`max77843-private.h`, especially `regmap_muic`, `regmap_chg`, shared IRQ, and MUIC register definitions.
- Integrates with extcon core through `extcon_set_state_sync()`.
- Probe creates a dummy MUIC I2C client, regmap, regmap IRQ chip, extcon device, then schedules delayed initial cable detection.

Risks:
- Several register writes ignore return values (`max77843_charger_set_otg_vbus()`, some debounce/path setup calls in probe), so hardware init failures can be silent.
- IRQ handler linearly searches `max77843_muic_irqs[]`; unknown IRQ still schedules work.
- Unsupported accessory ADC values return `-EAGAIN`/`-EINVAL`, so logs can be noisy on boards with unhandled accessories.
- Detach semantics rely on `prev_*` caches; any stale cache after unexpected register transitions could misreport disconnect type.

Study notes:
- Read `max77843_muic_adc_handler()` and `max77843_muic_chg_handler()` together: ADC decides accessory/dock/jig/MHL/host, charger path decides USB SDP/CDP/DCP/fast/slow and dock/GND charger overlays.
- Boot behavior matters: probe disables MUIC auto-detection bits, sets debounce, optionally forces UART for JIG-UART-OFF before full IRQ setup, then performs delayed cold-plug detection.

## `sources/bpf-next/drivers/extcon/extcon-max8997.c`
Purpose: MAX8997 MUIC extcon driver mapping MUIC ADC and charger states to USB/host/charger/MHL/dock/jig extcon notifications.

Important symbols/configuration:
- `struct max8997_muic_info` stores status bytes, previous ADC/charger type, work items, platform routing defaults (`path_usb`, `path_uart`), and optional platform init data.
- `muic_irqs[]` enumerates both MUIC and PMIC charger-related IRQs; probe maps them through `max8997->irq_domain`.
- `max8997_muic_set_path()` writes `CONTROL1/2` for switch routing and low-power/charge-pump enable.
- `max8997_muic_get_cable_type()` decodes either ADC or charger type and uses previous-type caching for detach interpretation.
- `max8997_muic_adc_handler()` handles host, MHL, USB device, dock, and jig-UART; many accessory/button types are explicitly ignored with `-EAGAIN`.
- `max8997_muic_chg_handler()` emits charger extcon states and conditionally routes USB-device mode when charger type is USB and ADC is open.

Dependencies/integration:
- Uses MAX8997 helper APIs (`max8997_bulk_read`, `max8997_update_reg`, `max8997_write_reg`) rather than raw regmap.
- Platform data can preload MUIC registers and override USB/UART routing plus boot-time cable-detect delay.
- Registers extcon device and reports state through extcon core.

Risks:
- A number of setup calls ignore return values (`max8997_muic_set_debounce_time()`, some platform init writes).
- IRQ work uses `info->irq` as the last-seen IRQ; rapid IRQ coalescing before work runs could compress multiple causes into one path.
- Many accessory codes are intentionally unimplemented, so feature completeness is board-specific.
- `pre_charger_type` exists in `struct max8997_muic_info` but is unused in visible code.

Study notes:
- Compare with `extcon-max77843.c`: the overall attach/detach caching pattern is similar, but MAX8997 relies more on platform data and simpler combined-state decoding.
- Cold-plug detection is deferred via `wq_detcable` after probe to emit initial uevents.

## `sources/bpf-next/drivers/extcon/extcon-palmas.c`
Purpose: TI Palmas/TWL6035 USB transceiver extcon driver handling VBUS and ID detection via PMIC IRQs or optional GPIO fallbacks.

Important symbols/configuration:
- `palmas_extcon_cable[]` exposes only `EXTCON_USB` and `EXTCON_USB_HOST`.
- `palmas_vbus_irq_handler()` updates device-mode state from PMIC interrupt line-state register.
- `palmas_id_irq_handler()` updates host-mode state from USB ID latch/source registers and clears latch bits.
- `palmas_gpio_id_detect()` and `palmas_gpio_id_irq_handler()` provide GPIO-based ID detection with optional software debounce.
- `palmas_enable_irq()` enables PMIC comparators/interrupts and performs cold-plug checks by directly invoking handlers after setup.

Dependencies/integration:
- Depends on `struct palmas_usb` and `struct palmas` definitions from the PMIC MFD layer; this file only manipulates fields exposed there.
- Reads DT booleans `ti,wakeup`, `ti,enable-id-detection`, `ti,enable-vbus-detection`; can switch to GPIO detection if `id`/`vbus` GPIOs are present.
- Uses regmap IRQ virqs from `palmas->irq_data` for PMIC interrupt routing and extcon for exported cable states.

Risks:
- Most `palmas_read()`/`palmas_write()` calls ignore return codes, so transient bus failures may silently desynchronize state.
- `palmas_gpio_id_detect()` updates host state only; GPIO VBUS fallback still reuses PMIC-oriented `palmas_vbus_irq_handler()`, so correctness depends on PMIC line-state semantics plus earlier GPIO remux.
- `msleep(30)` cold-plug delay is hardcoded and part-specific.

Study notes:
- The driver supports two detection architectures: PMIC comparator IRQs and GPIO-based sensing. Probe explicitly disables PMIC-mode booleans when GPIO descriptors exist.
- Suspend/resume only manage wake IRQs and re-run GPIO/PMIC detection on resume; no explicit state cache is kept here beyond `linkstat`.

## `sources/bpf-next/drivers/extcon/extcon-ptn5150.c`
Purpose: NXP PTN5150 USB-C CC logic driver exporting extcon USB/host state, programming a VBUS GPIO, and optionally controlling Type-C orientation and USB role-switch state.

Important symbols/configuration:
- `struct ptn5150_info` combines regmap, extcon, interrupt GPIO/IRQ, optional VBUS GPIO, `typec_switch`, and `usb_role_switch`.
- `ptn5150_check_state()` is the core state machine. It reads `PTN5150_REG_CC_STATUS`, decodes polarity and port attachment, updates extcon roles, toggles `vbus_gpiod`, sets orientation switch, and updates USB role switch.
- `ptn5150_irq_work()` clears interrupt status by reading `PTN5150_REG_INT_STATUS` and `PTN5150_REG_INT_REG_STATUS`; attach leads to full state check, otherwise it clears extcon state/orientation/role.
- `ptn5150_init_dev_type()` reads vendor/version and clears latched interrupts.
- Probe optionally gets IRQ from `i2c->irq` or an `"int"` GPIO and optionally a `"vbus"` GPIO.

Dependencies/integration:
- Uses regmap over I2C, extcon core, `usb_role_switch`, and `typec_switch`.
- DT must provide a `connector` child node if orientation switch lookup is needed; role switch is looked up first on the device, then via connector fwnode fallback.
- Resume simply schedules IRQ work to re-evaluate pending events.

Risks:
- `gpiod_set_value_cansleep(info->vbus_gpiod, ...)` is called without null checks in several paths after probe explicitly allows missing VBUS GPIO by setting `vbus_gpiod = NULL`; that is a likely null-deref path.
- `usb_role_switch_set_role()` and `typec_switch_set()` failures are logged but not recovered.
- Detach handling is interrupt-bit driven rather than full CC-status decode; behavior assumes attach vs detach interrupt semantics are reliable.

Study notes:
- The role naming is easy to misread: `PTN5150_DFP_ATTACHED` leads to `EXTCON_USB`/`USB_ROLE_DEVICE`, while `UFP_ATTACHED` leads to `EXTCON_USB_HOST`/`USB_ROLE_HOST`; the code treats the local port role from the controller’s perspective.
- Extcon properties are declared (`USB_VBUS`, `USB_TYPEC_POLARITY`) but visible code only drives extcon state, not these properties.

## `sources/bpf-next/drivers/extcon/extcon-qcom-spmi-misc.c`
Purpose: lightweight Qualcomm PM8941-style USB extcon driver that derives USB host/device presence from IRQ line levels for USB ID and VBUS.

Important symbols/configuration:
- `struct qcom_usb_extcon_info` holds the extcon instance, optional ID/VBUS IRQs, and a delayed debounce work item.
- `qcom_usb_extcon_detect_cable()` reads line level with `irq_get_irqchip_state()`, sets SuperSpeed property (`EXTCON_PROP_USB_SS`) to true whenever the relevant signal is active, and synchronizes USB/USB_HOST extcon state.
- Probe allocates/registers extcon, advertises `EXTCON_PROP_USB_SS` capability for both cables, requests `"usb_id"` and `"usb_vbus"` IRQs if present, and performs immediate initial detection.
- Suspend/resume only toggle wake capability on the two IRQs.

Dependencies/integration:
- No GPIO or register I/O; it depends entirely on named platform IRQs and the IRQ chip’s line-level query support.
- Extcon exports just USB and USB host roles.

Risks:
- SuperSpeed property is always set to `true` when active, so it is a capability hint rather than an actual negotiated speed signal.
- `irq_get_irqchip_state()` failure aborts the rest of detection for that work run.
- If both IRQs are absent, probe fails; if one is absent, semantics degrade to whichever signal is present.

Study notes:
- This is structurally a platform-IRQ analogue of `extcon-usb-gpio.c`: same debounce-through-delayed-work pattern, but no GPIO dependency and state is sampled through irqchip line state.

## `sources/bpf-next/drivers/extcon/extcon-rt8973a.c`
Purpose: Richtek RT8973A MUIC extcon driver that decodes cable/charger/jig events from I2C registers and maps them to extcon USB/host/DCP/JIG notifications.

Important symbols/configuration:
- `struct rt8973a_muic_info` holds regmap, regmap IRQ chip data, per-interrupt flags, register init table, delayed cold-plug detection, and an `auto_config` flag controlling whether manual switch routing is skipped.
- `rt8973a_reg_data[]` provides default CONTROL1 bring-up bits.
- `rt8973a_muic_get_cable_type()` combines `ADC` and `DEV1` to disambiguate open/USB/TA cases.
- `rt8973a_muic_cable_handler()` is the central mapper from event type plus decoded cable type to extcon ID and DM/DP switch configuration. It handles OTG host, DCP charger, JIG USB/UART, USB device, and ignores many unsupported/audio/reserved types.
- `rt8973a_muic_irq_handler()` translates virqs into boolean work flags (`irq_attach`, `irq_detach`, `irq_ovp`, `irq_otp`) and schedules process-context handling.

Dependencies/integration:
- Depends on register/IRQ constants from local header `extcon-rt8973a.h`.
- Uses regmap IRQ domain over the chip’s shared interrupt line, then requests threaded IRQs for each virtual IRQ.
- Exports extcon USB, USB host, USB SDP, USB DCP, and JIG.

Risks:
- `prev_cable_type` is a static local in `rt8973a_muic_cable_handler()`, so detach history is shared across all instances, not per-device.
- Probe queues delayed detection before calling `rt8973a_init_dev_type()`, so state sampling could race initialization on a very fast workqueue schedule.
- Many register writes in init path ignore return values.

Study notes:
- `auto_config` alters hardware-switch behavior significantly: with auto-configuration enabled, `rt8973a_muic_set_path()` becomes a no-op.
- OVP/OTP are modeled as forced detach events of the last seen cable.

## `sources/bpf-next/drivers/extcon/extcon-rt8973a.h`
Purpose: local hardware-definition header for RT8973A MUIC register addresses, bitfields, switch encodings, and interrupt numbers used by `extcon-rt8973a.c`.

Important symbols/configuration:
- `enum rt8973A_reg` enumerates the device’s register map up to `RT8973A_REG_END`.
- Macros define device ID fields, CONTROL1 bits, ADC masks, DEV1/DEV2 cable-identification bits, MANUAL_SW1/2 switch encodings, reset bit, and IRQ masks.
- `enum rt8973a_irq` defines logical interrupt indices used by regmap-IRQ setup.

Dependencies/integration:
- This header is private to the driver and provides the ABI between the C file and the chip register layout.
- Switch macros like `DM_DP_SWITCH_USB`/`UART` are consumed directly by the driver’s manual path programming.

Risks:
- There is visible naming inconsistency: many interrupt-mask macros use `RT9873A_...` instead of `RT8973A_...`; the `.c` file mostly uses the correctly named later `RT8973A_INT*` masks, so these earlier `RT9873A_*` definitions look unused and error-prone.
- No compile-time guard enforces consistency between enum order and regmap IRQ table order.

Study notes:
- The header shows why the C driver must read both ADC and DEV1/DEV2: open/ground ADC values are overloaded and need device-type bits for refinement.
- Manual switch encoding is packed into shared DP/DM bitfields, so `DM_DP_SWITCH_*` macros are pre-shifted values, not raw selectors.

## `sources/bpf-next/drivers/extcon/extcon-rtk-type-c.c`
Purpose: Realtek SoC-specific USB Type-C controller driver implemented as an extcon provider plus optional Type-C port, with direct MMIO register programming, SoC-specific calibration tables, efuse overrides, and a software polling/state machine around CC attach/detach.

Important symbols/configuration:
- `struct type_c_cfg` and many static `rtd*_*_type_c_cfg` instances encode per-SoC CC resistor/vref/debounce tuning.
- `struct type_c_data` is large: MMIO base, extcon, IRQ, optional Kylin RD-control GPIO, current CC parameters, attach/orientation/mode state, delayed work, debugfs nodes, and optional `typec_port`.
- `detect_type_c_state()` is the key state machine. It inspects raw CC status bits under a spinlock, applies extra delays/debounce for ambiguous transitions, and decides host/device attach/detach and CC1/CC2 orientation.
- `host_device_switch()` consumes that state, flips between scanning for host vs device when idle, and calls `connector_attached()` / `connector_detached()` which update extcon properties/states and Type-C roles.
- `setup_type_c_parameter()` derives register values from SoC tables plus efuse (`usb-cal` or `usb-type-c-cal`) depending on SoC family.
- `extcon_rtk_type_c_init()` writes the hardware parameters, starts in device-detect mode, schedules work, and lazily registers a `typec_port` from a `connector` child node.

Dependencies/integration:
- Integrates MMIO hardware registers directly, extcon properties (`VBUS`, polarity, SS), optional GPIO control, `soc_device_match()` for SoC families, nvmem cells for calibration, debugfs for parameter/status dumps, and the Type-C class.
- DT match data is essential; probe fails if no per-SoC config is associated with the compatible string.
- PM hooks fully quiesce/re-init the controller around suspend/resume.

Risks:
- The driver mixes spinlocks with blocking delays (`msleep`) by unlocking/relocking conditionally; this is deliberate but complex and timing-sensitive.
- Several register programming paths ignore or minimally check prior request results; `devm_request_irq()` return is not checked immediately after call in probe.
- State machine correctness depends on hardware-specific magic delays (`300 ms`, `5 ms`, `50 ms`) and analog threshold tuning from tables/efuse.
- Uses direct `free_irq()` in remove despite devm-requested IRQ, plus explicit `gpiod_put()` on a GPIO acquired via `fwnode_gpiod_get_index()`, so lifecycle handling is mixed-style.

Study notes:
- This is not a generic Type-C controller driver; it is a board/SoC-tuned detection engine with extcon as the primary outward API.
- Read in three layers: per-SoC parameter setup, low-level CC detection (`detect_host`/`detect_device`), then policy/workflow (`host_device_switch` and extcon/typec updates).

## `sources/bpf-next/drivers/extcon/extcon-sm5502.c`
Purpose: Silicon Mitus SM5502/SM5504/SM5703 MUIC extcon driver family with per-chip IRQ tables/register init tables and a shared attach/detach-to-extcon mapping path.

Important symbols/configuration:
- `struct sm5502_type` parameterizes chip differences: IRQ table, regmap IRQ chip, init register list, OTG device-type marker, and chip-specific IRQ parser.
- `sm5502_reg_data[]` vs `sm5504_reg_data[]` show different bring-up programming.
- `sm5502_muic_get_cable_type()` decodes ADC plus `DEV_TYPE1` to distinguish USB SDP, dedicated charger, OTG, and overloaded open/ground values.
- `sm5502_muic_cable_handler()` maps only a narrow set of recognized types to extcon states and manual switch/VBUS routing.
- `sm5502_parse_irq()` and `sm5504_parse_irq()` convert virqs into `irq_attach` / `irq_detach` flags; most other interrupts are acknowledged but ignored.

Dependencies/integration:
- Uses local header `extcon-sm5502.h` for register layout and switch encodings.
- Uses devm regmap IRQ chip setup and per-virq threaded handlers.
- Exposes USB, USB host, and USB charger SDP/DCP extcon states.

Risks:
- `prev_cable_type` in `sm5502_muic_cable_handler()` is static function-local, so detach history is shared globally across instances.
- The code handles only a subset of enumerated accessory types; many ADC codes simply return 0 with debug logging, so extcon coverage is intentionally incomplete.
- `sm5502_init_dev_type()` writes initialization registers by inverting some values in a non-obvious way; correctness depends on datasheet semantics of mask registers.
- Probe is misspelled `sm5022_muic_i2c_probe`, which is harmless but easy to grep past.

Study notes:
- The main architectural idea is “generic family driver + chip descriptor.” Compare `sm5502_data` and `sm5504_data` to see how new variants are slotted in.
- Cold-plug detection is delayed after probe, then `sm5502_init_dev_type()` programs defaults; ordering mirrors other MUIC drivers in this directory.

## `sources/bpf-next/drivers/extcon/extcon-sm5502.h`
Purpose: private register/bitfield header for SM5502/SM5504 MUIC family drivers.

Important symbols/configuration:
- `enum sm5502_reg` enumerates a large register map with explicit reserved slots up to `SM5502_REG_END`.
- Defines bitfields for device ID, CONTROL, interrupt masks, timing registers, device type registers, manual switch register encodings, and per-chip IRQ numbers/masks.
- Pre-shifted switch macros (`DM_DP_SWITCH_*`, `VBUSIN_SWITCH_*`) are used directly by the C driver when programming manual routing.
- Separate logical IRQ enums for SM5502 and SM5504 reflect different interrupt layouts.

Dependencies/integration:
- Consumed by `extcon-sm5502.c`; acts as the chip register ABI and compile-time source of per-variant constants.
- Encodes both identification (`DEV_TYPE1/2`) and switch-control semantics, which is why the C driver can decode cable type without consulting external tables.

Risks:
- There is a visible typo-like macro `SM5502_REG_DEV_TYPE1_AUDIO_TYPE1__MASK` with a double underscore and mismatched suffix; it may be unused but is a maintenance hazard.
- Header contains many reserved-register placeholders; accidental use of wrong enum slot would be hard to detect from code alone.

Study notes:
- The header makes clear that “open” vs “ground” ADC values are intentionally overloaded and must be paired with `DEV_TYPE1/2`.
- Timing-related defines are present but not used in visible driver code, suggesting either omitted features or future extension points.

## `sources/bpf-next/drivers/extcon/extcon-usb-gpio.c`
Purpose: generic GPIO-backed USB extcon driver for simple ID/VBUS-based USB/OTG detection.

Important symbols/configuration:
- `struct usb_extcon_info` contains optional ID/VBUS GPIOs, their IRQs, extcon device, and delayed debounce work.
- `usb_extcon_detect_cable()` implements the state table documented in comments: `USB_HOST` wins whenever ID is low; `USB` is only asserted when ID is high and VBUS is high.
- Probe requires at least one of `"id"` or `"vbus"` GPIOs, sets hardware debounce if supported, falls back to software debounce otherwise, requests both edge IRQs, and performs initial detection.
- Suspend/resume manage wake IRQ enablement and optionally switch pinctrl sleep/default states when wakeup is not used.

Dependencies/integration:
- Pure GPIO + extcon driver, with optional pinctrl PM support.
- DT compatible: `"linux,extcon-usb-gpio"`; platform ID also supported.

Risks:
- State model is intentionally simplified; with only one signal available, the code synthesizes the other (`ID=1` or `VBUS=ID`), which may not match all board wiring assumptions.
- `extcon_set_state_sync()` ordering clears inactive states first, which is correct but can transiently emit separate notifications rather than an atomic composite update.
- No extcon property capabilities are advertised; only raw cable states are exposed.

Study notes:
- This file is the reference minimal extcon pattern reused conceptually by `extcon-qcom-spmi-misc.c`.
- The long comment above `usb_extcon_detect_cable()` is the behavioral contract; the implementation follows it closely.

## `sources/bpf-next/drivers/extcon/extcon-usbc-cros-ec.c`
Purpose: ChromeOS EC-backed USB-C extcon driver that queries EC PD state and publishes USB device/host plus DisplayPort state and properties.

Important symbols/configuration:
- `struct cros_ec_extcon_info` caches current data role, power role, DP enablement, USB3 mux enablement, power type, EC port ID, and an EC notifier block.
- `cros_ec_pd_command()` is a generic EC command wrapper used by all PD queries.
- Query helpers:
  - `cros_ec_usb_get_power_type()`
  - `cros_ec_usb_get_pd_mux_state()`
  - `cros_ec_usb_get_role()`
  - `cros_ec_pd_get_num_ports()`
- `extcon_cros_ec_detect_cable()` is the main translator from EC PD state to extcon state/properties. It suppresses `EXTCON_USB` for “wall wart” charger cases even if the EC reports UFP data role.
- `extcon_cros_ec_event()` listens for EC host events `PD_MCU` and `USB_MUX` and re-runs detection.

Dependencies/integration:
- Depends on ChromeOS EC core, EC command structs from `cros_ec_commands.h`, EC transport from `cros_ec_proto.h`, and extcon property support for VBUS, Type-C polarity, SS, and DP HPD.
- Uses DT property `google,usb-port-id` or platform device ID to choose the EC port.

Risks:
- All state is polled from the EC on each relevant event; if EC event delivery is missed, state may remain stale until resume or another event.
- The “wall wart” filter is heuristic and explicitly incomplete per comment; some USB-C chargers/peripherals may be miscategorized.
- HPD handling is edge-like: when only `hpd` changes, it updates only the DP property without rewriting the rest of state.

Study notes:
- This driver is more policy-heavy than most extcon drivers here because the EC already abstracts low-level detection; the Linux side mostly converts EC PD roles/mux flags into extcon semantics.
- It is also one of the few extcon drivers here that exports DisplayPort state and HPD.

## `sources/bpf-next/drivers/extcon/extcon-usbc-tusb320.c`
Purpose: TI TUSB320/TUSB320L USB-C CC controller driver combining extcon export with optional Type-C class and USB role-switch integration.

Important symbols/configuration:
- `struct tusb320_priv` stores regmap, extcon, variant ops, current attached state, optional `typec_port`, connector fwnode, and optional `usb_role_switch`.
- Variant abstraction:
  - `tusb320_ops` uses direct mode writes.
  - `tusb320l_ops` wraps mode changes by disabling/re-enabling the CC state machine and can read a revision register.
- `tusb320_check_signature()` validates the device signature by reading registers 0-7 in reverse order.
- `tusb320_state_update_handler()` reads `REG9`, checks/clears interrupt status, updates extcon state, and if Type-C support is enabled also updates orientation, mode, power/data roles, power opmode, and USB role switch.
- `tusb320_reset()` sets default mode and triggers soft reset, then probe re-reads state because reset may change attachment/polarity.
- `tusb320_typec_probe()` is optional and driven by a `connector` child node via `typec_get_fw_cap()`.

Dependencies/integration:
- Uses regmap I2C, extcon, Type-C class, optional connector firmware node, and USB role switch.
- DT compatible differentiates `"ti,tusb320"` and `"ti,tusb320l"` by attaching different ops tables.

Risks:
- Mode changes are forbidden while attached (`-EBUSY`), so external Type-C port-type requests can fail depending on cable state.
- Probe resets the chip after initial state sampling; that is deliberate but means attached-state side effects may change twice during startup.
- `usb_role_switch_set_role()` return is ignored in `tusb320_typec_irq_handler()`.
- Only polarity property is advertised via extcon; Type-C power/current details are kept in the Type-C subsystem, not extcon.

Study notes:
- The file cleanly separates extcon responsibilities (`tusb320_extcon_irq_handler()`) from richer Type-C behavior (`tusb320_typec_irq_handler()`).
- Accessory handling is limited to audio/debug interpretations; alt modes beyond that are not represented in visible code.
