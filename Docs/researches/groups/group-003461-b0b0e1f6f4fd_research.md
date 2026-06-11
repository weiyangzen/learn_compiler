## `sources/bpf-next/drivers/usb/typec/anx7411.c`
- Purpose: I2C driver for the Analogix ANX7411 Type-C/PD controller. It bridges chip-specific TCPC/SPI-side registers into the kernel Type-C class, USB role switch, altmode registration, and a `power_supply` view of negotiated power.
- Important symbols/configuration: `struct anx7411_data` is the driver state; `struct typec_params` caches negotiated roles/orientation/PDOs/altmodes. `anx7411_config()` programs PD revision, interrupt masks, VBUS thresholds, optional source/sink PDO payloads, and sink watt/voltage limits parsed from the `connector` fwnode (`power-role`, `data-role`, `try-power-role`, `source-pdos`, `sink-pdos`, `op-sink-microwatt`). `anx7411_work_func()` is the central interrupt worker.
- Dependencies/integration: depends on I2C SMBus block access, Type-C core (`typec_register_port`, partner/altmode APIs, `typec_set_*` role/orientation helpers), optional `usb_role_switch`, optional orientation/mode switch child nodes, runtime PM, GPIO IRQ fallback, and power-supply class reporting.
- Risks: heavy state changes happen from the workqueue using chip interrupt bits and cached state; several helper calls ignore return values (`anx7411_cc_status_detect()` drops inner errors, `anx7411_send_msg()` results in `anx7411_config()` are mostly not checked individually). Altmode support is capped by `MAX_ALTMODE == 2`. There is an obvious duplicate `#define CC1_RD` and several typos (`SYSTEM_STSTUS`, `ASSIGMENT`) that do not break behavior but complicate study.
- Study notes: follow the flow `probe -> typec_*_probe -> anx7411_typec_check_connection()` for cold-start state sync, then `anx7411_work_func()` for steady-state updates. For PD/altmode behavior, the firmware message path is `anx7411_process_cmd() -> anx7411_parse_cmd()`.

## `sources/bpf-next/drivers/usb/typec/bus.c`
- Purpose: implements the `typec` bus for alternate mode devices and exports the core cross-device altmode operations (`notify`, `enter`, `exit`, `attention`, VDM helpers, cable-plug variants).
- Important symbols/configuration: `typec_altmode_notify()` first programs mux/retimer state on the relevant port altmode, then forwards to partner driver callbacks; `typec_altmode_enter()`/`exit()` always force `TYPEC_STATE_SAFE` before delegating. `typec_bus` defines bus matching, uevents, probe/remove hooks, and a small sysfs attribute set.
- Dependencies/integration: built on `struct altmode` from `bus.h`, and on mux/retimer helpers from `mux.h` and `retimer.h`. Matching only binds partner altmodes against `typec_altmode_driver.id_table` by SVID.
- Risks: ownership rules depend on correct `partner` wiring from the class layer; many APIs return `0` on null input and `-ENODEV` on missing partners, so callers need to distinguish “no-op” from real success. `typec_remove()` forcibly returns the hardware to safe state if an altmode remains active.
- Study notes: this file is the API bridge between generic altmode drivers and lower-level port drivers. Read it together with `class.c`, which creates/binds the underlying altmode devices.

## `sources/bpf-next/drivers/usb/typec/bus.h`
- Purpose: private header for the Type-C altmode bus implementation.
- Important symbols/configuration: `struct altmode` wraps public `struct typec_altmode` with internal bus/class state: mux/retimer handles, supported roles, sysfs group storage, and relationship pointers to partner and cable-plug altmodes.
- Dependencies/integration: included by `bus.c` and `class.c`; `to_altmode()` is the key cast used throughout the stack.
- Risks: `plug[2]` hardcodes two cable-plug slots, matching current SOP’/SOP’’ assumptions.
- Study notes: this wrapper explains how public altmode objects acquire internal linkage and switch programming context.

## `sources/bpf-next/drivers/usb/typec/class.c`
- Purpose: the main USB Type-C class implementation. It registers ports/partners/cables/plugs/altmodes as devices, exposes sysfs state, tracks roles/orientation/power mode, and wires partner and altmode relationships.
- Important symbols/configuration: `typec_register_port()`, `typec_register_partner()`, `typec_register_cable()`, `typec_*_register_altmode()` are the core constructors. Public update entry points include `typec_set_data_role()`, `typec_set_pwr_role()`, `typec_set_vconn_role()`, `typec_set_pwr_opmode()`, `typec_set_orientation()`, and `typec_partner_set_identity()`. `typec_port_register_altmodes()` auto-creates port altmodes from an `altmodes` child fwnode list with `svid`/`vdo`.
- Dependencies/integration: depends on the bus layer, mux/retimer classes, USB PD helpers, sysfs, uevents, and firmware property parsing. Port creation immediately acquires switch/mux/retimer handles and links optional USB PD objects.
- Risks: a large amount of behavior is policy-heavy and sysfs-driven; driver callbacks must obey locking and state sequencing. Altmode partner linkage relies on device enumeration and SVID matching, so ordering matters. `typec_unregister_partner()` clears `port->usb2_dev`/`usb3_dev`, which matters if other code assumes those references survive detach.
- Study notes: the file is the control plane of the subsystem. For bring-up, trace `typec_register_port()` first, then the partner/altmode registration helpers, then the exported `typec_set_*` reporters that low-level drivers call.

## `sources/bpf-next/drivers/usb/typec/class.h`
- Purpose: private data structure definitions for the Type-C class.
- Important symbols/configuration: defines `struct typec_port`, `typec_partner`, `typec_cable`, and `typec_plug`, including cached roles, PD/SVDM metadata, device linkage hooks, mux/switch/retimer handles, and per-parent altmode ID allocators.
- Dependencies/integration: shared by core Type-C class sources and helper drivers. The `is_typec_*()` and `to_typec_*()` helpers are widely used for runtime type checks and casts.
- Risks: `usb2_dev`/`usb3_dev` are single pointers rather than a list, explicitly noted as a limitation in the comment.
- Study notes: this header is the map for state ownership across the subsystem; many exported helpers in `class.c` mutate fields defined here.

## `sources/bpf-next/drivers/usb/typec/hd3ss3220.c`
- Purpose: TI HD3SS3220 dual-role Type-C port controller driver. It exposes the chip as a Type-C port plus USB role switch coordination, with optional VBUS regulator control.
- Important symbols/configuration: `hd3ss3220_set_power_opmode()`, `hd3ss3220_set_port_type()`, and `hd3ss3220_set_source_pref()` translate Type-C policy into register bitfields. `hd3ss3220_set_role()` derives host/device attachment from chip status and updates both `usb_role_switch` and Type-C data role. DT/fwnode properties used: `power-role`, `try-power-role`, `typec-power-opmode`, optional `vbus`, optional `id` GPIO.
- Dependencies/integration: uses regmap over I2C, Type-C class ops (`try_role`, `port_type_set`), `usb_role_switch`, optional IRQ or polling fallback, and optional regulator/GPIO handling.
- Risks: the chip does not support PD, so `TYPEC_PWR_MODE_PD` is explicitly rejected. Polling mode reschedules every second indefinitely. VBUS control policy changes when an `id_gpiod` exists versus when it does not.
- Study notes: read `probe()` as the configuration recipe: acquire connector fwnode, build `typec_capability`, register port, then choose interrupt-driven vs polling state tracking.

## `sources/bpf-next/drivers/usb/typec/mode_selection.c`
- Purpose: priority-based alternate mode selection engine for a partner. It tries partner altmodes in order, handles timeout/failure, and tracks the currently active SVID.
- Important symbols/configuration: `struct mode_selection` owns the sorted `mode_list`, delayed work, timeout, and retry delay. `typec_mode_selection_start()` collects partner altmodes that implement `ops->activate`, sorts by `priority`, and schedules work. `typec_altmode_state_update()` is the callback altmode drivers use to report success/failure.
- Dependencies/integration: depends on partner altmode devices created by the Type-C class and on driver-provided `activate` callbacks. `partner->sel` in `struct typec_partner` is the attachment point.
- Risks: activation deliberately drops `sel->lock` around `device_for_each_child()` to avoid deadlock, so correctness depends on the mode list remaining stable. Only one active SVID is tracked. If a driver never calls `typec_altmode_state_update()`, the work item converts the attempt into `-ETIMEDOUT`.
- Study notes: this is policy, not discovery. It does not negotiate modes itself; it sequences already-registered partner altmodes.

## `sources/bpf-next/drivers/usb/typec/mux.c`
- Purpose: core support for Type-C orientation switches and mode muxes, including device registration and graph/fwnode-based aggregation of multiple underlying switch/mux devices.
- Important symbols/configuration: `fwnode_typec_switch_get()` and `fwnode_typec_mux_get()` search firmware graph connections tagged with `orientation-switch` or `mode-switch`; `typec_switch_set()` and `typec_mux_set()` fan out state updates across up to `TYPEC_MUX_MAX_DEVS` devices. Registration APIs are `typec_switch_register()` and `typec_mux_register()`.
- Dependencies/integration: depends on the `typec_mux_class` class, firmware graph matching, module refcounting for provider drivers, and the Type-C class calling these helpers from port/altmode logic.
- Risks: aggregation capacity is fixed at 3 devices. Partial programming failures stop on the first hard error, so multi-device topologies can be left partly updated. Discovery returns `-EPROBE_DEFER` if any linked provider exists in firmware but is not yet registered.
- Study notes: this file is the generic plumbing used by most concrete mux/retimer drivers in `drivers/usb/typec/mux/`.

## `sources/bpf-next/drivers/usb/typec/mux.h`
- Purpose: private header defining the registered switch and mux device wrappers.
- Important symbols/configuration: `struct typec_switch_dev` and `struct typec_mux_dev` each hold a `struct device` plus their callback function pointer; `to_typec_switch_dev()` / `to_typec_mux_dev()` provide casts.
- Dependencies/integration: used by `mux.c` and by provider drivers that register a switch or mux.
- Risks: minimal; the abstractions are intentionally thin.
- Study notes: useful mainly to understand the object types stored inside aggregated `struct typec_switch` / `struct typec_mux`.

## `sources/bpf-next/drivers/usb/typec/mux/Kconfig`
- Purpose: Kconfig menu for concrete Type-C mux/demux/redriver/retimer drivers.
- Important symbols/configuration: defines feature symbols such as `TYPEC_MUX_FSA4480`, `TYPEC_MUX_GPIO_SBU`, `TYPEC_MUX_INTEL_PMC`, `TYPEC_MUX_IT5205`, `TYPEC_MUX_NB7VPQ904M`, `TYPEC_MUX_PS883X`, `TYPEC_MUX_PTN36502`, and `TYPEC_MUX_TUSB1046`, with their `depends on` and `select` relationships.
- Dependencies/integration: feeds the `mux/Makefile` object list and constrains build visibility on I2C, ACPI, DRM, `REGMAP_I2C`, `USB_ROLE_SWITCH`, or Intel SCU IPC support.
- Risks: some drivers pull DRM AUX bridge support conditionally, so enablement can affect graphics-related dependency closure.
- Study notes: this is the subsystem inventory for selectable mux implementations.

## `sources/bpf-next/drivers/usb/typec/mux/Makefile`
- Purpose: build map from Kconfig symbols to mux driver objects.
- Important symbols/configuration: each `obj-$(CONFIG_...) += ...o` line corresponds directly to one concrete driver module.
- Dependencies/integration: paired one-to-one with `mux/Kconfig`.
- Risks: none beyond ordinary Kbuild object inclusion.
- Study notes: quickest way to confirm module filenames produced by the mux menu.

## `sources/bpf-next/drivers/usb/typec/mux/fsa4480.c`
- Purpose: ON Semi FSA4480 analog audio/SBU mux driver that exposes both orientation-switch and mode-switch functionality.
- Important symbols/configuration: `fsa4480_set()` computes register programming from cached orientation, `state->mode`, and `state->alt->svid`; it supports USB, DP pin assignments, and audio accessory mode. `fsa4480_parse_data_lanes_mapping()` optionally flips SBU handling based on endpoint `data-lanes`.
- Dependencies/integration: regmap over I2C, optional `vcc` regulator, Type-C switch/mux registration, and DP altmode definitions.
- Risks: register writes inside `fsa4480_set()` largely ignore failures. Unsupported altmodes/modes return `-EOPNOTSUPP`. `state->alt` is assumed non-null when `mode >= TYPEC_STATE_MODAL`.
- Study notes: good example of a device that combines orientation and mode policy in one chip and serializes both via a mutex.

## `sources/bpf-next/drivers/usb/typec/mux/gpio-sbu-mux.c`
- Purpose: generic GPIO-driven SBU mux/switch for systems with simple external enable/select lines.
- Important symbols/configuration: `gpio_sbu_switch_set()` tracks orientation-driven swapping and disable-on-none; `gpio_sbu_mux_set()` enables SBU routing only for DP-related states (`TYPEC_DP_STATE_C/D/E`), leaving USB/safe disabled.
- Dependencies/integration: platform driver, GPIO consumer API, Type-C switch/mux registration.
- Risks: mode handling is intentionally narrow; unsupported states are silently ignored. If `enable_gpio` is absent, mux operations return `-EOPNOTSUPP`.
- Study notes: this is a minimal hardware adapter, useful as a reference for non-I2C mux providers.

## `sources/bpf-next/drivers/usb/typec/mux/intel_pmc_mux.c`
- Purpose: Intel PMC firmware-controlled Type-C mux/role-switch driver for ACPI platforms, with support for USB, DP, Thunderbolt, USB4, HPD, and debugfs status inspection.
- Important symbols/configuration: `pmc_usb_command()` wraps SCU IPC messaging with retry-on-busy. `pmc_usb_mux_dp()`, `pmc_usb_mux_tbt()`, and `pmc_usb_mux_usb4()` translate Type-C state objects into PMC OOB protocol packets. `pmc_usb_register_port()` creates one orientation switch, one mux, and one `usb_role_switch` per child fwnode, using `usb2-port-number`, `usb3-port-number`, optional `sbu-orientation`, and optional `hsl-orientation`.
- Dependencies/integration: ACPI device discovery, Intel SCU IPC, IOM MMIO status registers, Type-C switch/mux class, USB role switch, DP/TBT/USB4 protocol headers, debugfs, DRM AUX bridge awareness only indirectly through altmode data.
- Risks: correctness depends on matching platform-specific IOM register layout tables. Several hardware-family branches distinguish TBT-style vs non-TBT-style PMC behavior. Multi-port cleanup is manual and assumes partial-registration order.
- Study notes: this is the most platform-firmware-heavy implementation in the set; the important mental model is “Type-C core emits abstract state, PMC driver encodes it into SoC mailbox/MMIO commands.”

## `sources/bpf-next/drivers/usb/typec/mux/it5205.c`
- Purpose: ITE IT5205 passive mux driver exposing orientation switch plus DP/USB mode muxing, with optional CSBU over-voltage protection.
- Important symbols/configuration: `it5205_switch_set()` toggles polarity bit; `it5205_mux_set()` maps Type-C USB/DP states into `IT5205_REG_MUXCR`. `it5205_enable_ovp()` programs Vref, OVP threshold, interrupt unmasking, and CSBU switch enable. Optional DT boolean `ite,ovp-enable` enables the IRQ path.
- Dependencies/integration: I2C regmap, mandatory `vcc` regulator, Type-C switch/mux registration, optional IRQ.
- Risks: `it5205_mux_set()` dereferences `state->alt->svid` when `state->mode >= TYPEC_STATE_MODAL`, so callers must supply a valid altmode pointer. The driver does not model retimer behavior, only muxing/polarity.
- Study notes: probe sequence includes a hardcoded power-up delay, chip ID verification, then default USB-mode initialization.

## `sources/bpf-next/drivers/usb/typec/mux/nb7vpq904m.c`
- Purpose: OnSemi NB7VPQ904M Type-C redriver/retimer driver that also fronts an orientation switch and forwards downstream mux programming.
- Important symbols/configuration: `nb7vpq904m_set()` programs channel EQ/gain/loss profiles for safe, USB, DP 4-lane, and DP+USB states. `nb7vpq904m_sw_set()` forwards orientation to an underlying switch from firmware graph, then reprograms the chip. `nb7vpq904m_retimer_set()` updates this chip and then forwards the same state to an underlying mux.
- Dependencies/integration: I2C regmap, optional `enable` GPIO and `vcc` regulator, firmware-graph switch/mux discovery, `typec_retimer_register()`, and DRM AUX bridge registration. Endpoint `data-lanes` may invert lane mapping.
- Risks: removal relies on `i2c_get_clientdata(client)` but `probe()` never calls `i2c_set_clientdata()`, which is a visible lifetime bug. The driver assumes the underlying switch/mux exist and are ordered correctly in firmware.
- Study notes: this is a layered provider: it behaves as a retimer/switch externally while delegating some switching to other providers.

## `sources/bpf-next/drivers/usb/typec/mux/pi3usb30532.c`
- Purpose: simple Pericom PI3USB30532 cross-switch driver for orientation and USB/DP muxing.
- Important symbols/configuration: one cached config byte `conf`; `pi3usb30532_sw_set()` toggles the swap bit or opens the switch on disconnect, and `pi3usb30532_mux_set()` selects USB, 4-lane DP, or USB+2-lane DP.
- Dependencies/integration: direct SMBus byte access, mutex for config serialization, Type-C switch/mux registration.
- Risks: only supports the DP pin assignments explicitly handled in the switch register; unsupported states fall through without changing config. No regmap or richer validation.
- Study notes: smallest I2C mux implementation in the set and a good baseline for understanding the switch/mux callback contract.

## `sources/bpf-next/drivers/usb/typec/mux/ps883x.c`
- Purpose: Parade PS883x USB retimer driver that exposes orientation-switch and retimer interfaces, and forwards state to a downstream mux.
- Important symbols/configuration: `ps883x_set()` encodes USB, DP, TBT, and USB4 link state into three connection-status registers based on `typec_retimer_state`. `ps883x_enable_vregs()`/`disable_vregs()` implement a strict multi-rail power sequence. `probe()` also handles XO clock enable and reset GPIO sequencing.
- Dependencies/integration: I2C regmap, many regulators, clock, reset GPIO, underlying switch/mux acquisition via core helpers, Type-C retimer registration, and DRM AUX bridge registration.
- Risks: power/reset sequencing is timing-sensitive and encoded directly in probe/remove paths. Like similar layered drivers, it depends on an underlying mux and switch already being discoverable. `state->data` is type-dependent and must match the selected mode/SVID.
- Study notes: this is the strongest example of a retimer provider that does not terminate the path; after configuring itself it forwards the same state to another mux layer.

## `sources/bpf-next/drivers/usb/typec/mux/ptn36502.c`
- Purpose: NXP PTN36502 Type-C driver acting as orientation switch plus retimer, with downstream mux forwarding.
- Important symbols/configuration: `ptn36502_set()` maps safe/USB/DP states to device mode, AUX crossbar, DP link rate, and lane equalization registers. `ptn36502_detect()` verifies chip ID/revision. The device uses a single optional `vdd18` regulator.
- Dependencies/integration: I2C regmap, optional regulator, firmware-graph switch/mux discovery, retimer registration, DRM AUX bridge registration.
- Risks: removal again relies on `i2c_get_clientdata(client)` but `probe()` never stores clientdata, mirroring the bug visible in `nb7vpq904m.c`. DP configuration is fixed to HBR2 plus hardcoded lane settings; there is no dynamic tuning path.
- Study notes: architecturally very similar to `nb7vpq904m.c`, but with simpler power handling and PTN36502-specific register programming.

## `sources/bpf-next/drivers/usb/typec/mux/tusb1046.c`
- Purpose: TI TUSB1046 I2C crosspoint switch driver exposing separate orientation-switch and mode-switch callbacks.
- Important symbols/configuration: both callbacks serialize access to `TUSB1046_REG_GENERAL`; `tusb1046_switch_set()` toggles `FLIPSEL`, and `tusb1046_mux_set()` updates `CTLSEL` for USB3, 4-lane DP, USB3+2-lane DP, or disabled.
- Dependencies/integration: SMBus byte access, mutex, Type-C switch/mux registration, DP altmode identifiers.
- Risks: modal operation assumes `state->alt` is valid when `mode >= TYPEC_STATE_MODAL`. There is no explicit chip-ID or presence validation in probe beyond successful registration/use.
- Study notes: very small and direct; useful for understanding the minimum implementation needed for a mux-only I2C device.
