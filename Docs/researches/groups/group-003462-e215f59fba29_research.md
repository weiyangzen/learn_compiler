## `sources/bpf-next/drivers/usb/typec/mux/wcd939x-usbss.c`
- **Purpose:** I2C driver for Qualcomm `wcd9390-usbss`, exposing a Type-C switch and mux that programs an external USB/DP/audio crosspoint.
- **Key symbols/config:** `struct wcd939x_usbss` stores regmap, regulator/GPIO handles, downstream codec mux/switch, and current `orientation/mode/svid`. `wcd939x_usbss_set()` is the main state machine: it decodes USB/DP/audio mode, clears prior switch state, then programs audio accessory, USB SS, and DP AUX routing registers. `wcd939x_usbss_coeff_init[]` seeds analog linearizer coefficients for audio mode.
- **Dependencies/integration:** Uses `regmap`, optional `reset` GPIO, optional `vdd` regulator, Type-C class APIs (`typec_switch_register`, `typec_mux_register`), and forwards final orientation/mux events to a codec-side mux/switch obtained from firmware (`fwnode_typec_mux_get`, `fwnode_typec_switch_get`).
- **Risks:** Large register script with many ordered side effects and timing gaps (`usleep_range`, `msleep`) is sensitive to hardware sequencing. The coefficient init loop ignores `regmap_update_bits()` return values. Mode handling supports only USB, audio, and DP Alt Mode combinations explicitly enumerated here.
- **Study notes:** Probe performs power/reset bring-up, sets manual source select, enables dynamic boosting, enables the device bit in `SWITCH_SETTINGS_ENABLE`, then initializes SAFE mode before registering Type-C endpoints.

## `sources/bpf-next/drivers/usb/typec/pd.c`
- **Purpose:** Implements the USB Power Delivery sysfs object model: a top-level PD device, capability sets, and per-PDO child devices with typed attribute groups.
- **Key symbols/config:** `struct pdo` wraps a device plus `pdo` value and `object_position`. `add_pdo()` selects `device_type` and sysfs naming from PDO/APDO type tables; only PPS and SPR AVS APDOs are supported. `usb_power_delivery_register[_capabilities]()` allocate/register devices, while `*_unregister*()` tear them down.
- **Dependencies/integration:** Relies on helpers/macros from `<linux/usb/pd.h>` for decoding PDO fields, and on the device model/sysfs/class infrastructure. `pd_class` is the shared class for all `usb_power_delivery` instances.
- **Risks:** Unsupported APDO kinds are silently skipped after a warning, so sysfs is incomplete by design for newer capability types. Child PDO visibility logic hides many fixed-supply attributes for non-first PDOs; consumers must not assume every file appears on every PDO entry.
- **Study notes:** This file is mostly data-model plumbing: attribute groups encode spec fields into human-readable sysfs, and exported symbols are the kernel-facing API for other Type-C/PD drivers.

## `sources/bpf-next/drivers/usb/typec/pd.h`
- **Purpose:** Internal header defining the concrete `usb_power_delivery` and `usb_power_delivery_capabilities` objects used by `pd.c`.
- **Key symbols/config:** `struct usb_power_delivery` stores `dev`, numeric `id`, PD `revision`, and optional `version`. `struct usb_power_delivery_capabilities` links a capabilities device to its parent PD object and `typec_role`.
- **Dependencies/integration:** Includes core device and Type-C headers; provides `to_usb_power_delivery*()` container helpers and init/exit/find prototypes.
- **Risks:** This is internal shape definition, so any external code depending on layout would be tightly coupled.
- **Study notes:** The header is intentionally small; most behavior lives in `pd.c`.

## `sources/bpf-next/drivers/usb/typec/port-mapper.c`
- **Purpose:** ACPI-only utility that maps a Type-C connector device to sibling ACPI devices sharing the same `_PLD`, then binds them with the component framework.
- **Key symbols/config:** `typec_link_ports()` scans all ACPI devices via `acpi_bus_for_each_dev()`, uses `pld_crc` matching, and builds a `component_match`. `typec_port_match()` can also add USB4-port matching if the ACPI node exposes `usb4-host-interface`.
- **Dependencies/integration:** Depends on ACPI companion data, the Linux component framework, and helper matchers like `device_match_fwnode()` and `usb4_usb3_port_match()`.
- **Risks:** Matching is heuristic on shared `_PLD` CRC, which may be ambiguous if firmware reuses physical-location data across unrelated devices. Commented limitation: one component master per connector currently constrains expansion.
- **Study notes:** The file does not create policy; it only wires connector objects to other device objects so they can bind/unbind together.

## `sources/bpf-next/drivers/usb/typec/retimer.c`
- **Purpose:** Generic Type-C retimer class support: discovery by firmware graph, lifetime management, and registration helpers.
- **Key symbols/config:** `fwnode_typec_retimer_get()` searches connections named `"retimer-switch"` and returns either a live retimer, `NULL`, or `-EPROBE_DEFER`. `typec_retimer_register()` allocates a `struct typec_retimer`, installs the callback from `typec_retimer_desc`, and registers it in `retimer_class`.
- **Dependencies/integration:** Uses generic device/class APIs, `fwnode_connection_find_match()`, module refcounting (`try_module_get/module_put`), and the public `<linux/usb/typec_retimer.h>` interface.
- **Risks:** Module ownership is pinned through `retimer->dev.parent->driver->owner`; missing or unusual parent driver setup would break that assumption. `typec_retimer_set()` intentionally treats `NULL`/ERR pointers as no-op success.
- **Study notes:** The file is a thin registry layer; hardware-specific retimer behavior lives in provider drivers via the `set` callback.

## `sources/bpf-next/drivers/usb/typec/retimer.h`
- **Purpose:** Internal definition of the retimer device wrapper.
- **Key symbols/config:** `struct typec_retimer` holds `struct device dev` plus `typec_retimer_set_fn_t set`. `typec_retimer_dev_type` and `is_typec_retimer()` support class/type discrimination.
- **Dependencies/integration:** Bridges public retimer API types to the internal device-model wrapper used by `retimer.c`.
- **Risks:** Minimal; the main coupling point is that device type equality is used for identification.
- **Study notes:** Small header, primarily for internal class plumbing.

## `sources/bpf-next/drivers/usb/typec/rt1719.c`
- **Purpose:** I2C driver for Richtek RT1719, implemented as a sink-only Type-C/USB-PD controller with power-supply exposure and limited data-role swap support.
- **Key symbols/config:** `struct rt1719_data` tracks port, partner, role switch, power-supply object, PDO cache, sink capability tables, and connection state. `rt1719_irq_handler()` is the event hub: it updates attach/detach, source PDOs, data-role swap completion, and PD-ready state. `rt1719_usbpd_request_voltage()` requests a new fixed-voltage PDO by programming `TXCTRL1/TXCTRL2` and waiting on `req_completion`.
- **Dependencies/integration:** Uses `regmap_raw_read/write` for little-endian multi-byte registers, Type-C partner/port APIs, `usb_role_switch`, and the power-supply framework for reporting negotiated voltage/current and accepting `VOLTAGE_NOW` writes.
- **Risks:** Voltage-selection logic only supports a fixed set of sink voltages (5/9/12/15/20 V) and only fixed PDO source matches. Completion waits are hardcoded to 400 ms. `rt1719_update_operating_status()` assumes `spdo_sel` maps to a fixed PDO and returns early for unfamiliar voltages.
- **Study notes:** The driver models the controller as a Type-C sink with DRD data role. It derives local sink capabilities from a large `rt1719_psel_caps[]` table, not from device tree.

## `sources/bpf-next/drivers/usb/typec/stusb160x.c`
- **Purpose:** I2C driver for STUSB160x Type-C controllers, handling basic attach/detach, role/VCONN/VBUS management, and optional interrupt-driven runtime updates.
- **Key symbols/config:** `struct stusb160x` stores supplies, Type-C objects, selected port type/opmode, and `usb_role_switch`. The regmap config marks read-clear transition registers as `precious`/`volatile`. `stusb160x_attach()` registers a partner, optionally enables VBUS source supply, and updates Type-C power/data/VCONN roles.
- **Dependencies/integration:** Uses regmap, optional regulators (`vsys`, `vdd`, `vconn`), Type-C class APIs, and `fwnode_usb_role_switch_get()` when IRQs are present.
- **Risks:** No PD support here; `typec-power-opmode` rejects `TYPEC_PWR_MODE_PD`. Probe includes a `fw_devlink_purge_absent_suppliers()` workaround because the connector child node is parsed but not materialized as a device. Runtime behavior differs significantly depending on whether an IRQ exists.
- **Study notes:** Firmware can override chip-detected port type and advertised current via connector node properties. Suspend/resume re-syncs regcache and replays attach state.

## `sources/bpf-next/drivers/usb/typec/tcpm/Kconfig`
- **Purpose:** Build-time configuration for TCPM core and its controller drivers.
- **Key symbols/config:** `TYPEC_TCPM` is the core tristate and selects `USB_ROLE_SWITCH` and `POWER_SUPPLY`. `TYPEC_TCPCI` gates TCPCI-based drivers. Other options enable specific controllers such as `TYPEC_FUSB302`, `TYPEC_WCOVE`, and `TYPEC_QCOM_PMIC`.
- **Dependencies/integration:** Expresses subsystem prerequisites like `USB`, `I2C`, `DRM`, Qualcomm architecture gating, and MFD dependencies for Mediatek/Intel parts.
- **Risks:** Feature visibility is fragmented behind nested `if TYPEC_TCPM` / `if TYPEC_TCPCI`; enabling a leaf driver without understanding parent symbols will fail.
- **Study notes:** `TYPEC_QCOM_PMIC` is the notable non-TCPCI TCPM backend in this subset.

## `sources/bpf-next/drivers/usb/typec/tcpm/Makefile`
- **Purpose:** Maps Kconfig selections to object files for TCPM-related drivers.
- **Key symbols/config:** `tcpm.o` is built from `CONFIG_TYPEC_TCPM`; `tcpci.o` from `CONFIG_TYPEC_TCPCI`; various chip-specific objects are added conditionally. `tcpci_maxim` is a composite object built from `tcpci_maxim_core.o` plus `maxim_contaminant.o`.
- **Dependencies/integration:** Also delegates Qualcomm PMIC support to the `qcom/` subdirectory when `CONFIG_TYPEC_QCOM_PMIC` is enabled.
- **Risks:** Object composition matters for symbol visibility; e.g. Maxim contaminant support is not standalone.
- **Study notes:** This file is the top-level build graph for the TCPM portion of the subset.

## `sources/bpf-next/drivers/usb/typec/tcpm/fusb302.c`
- **Purpose:** Fairchild FUSB302 Type-C port controller driver integrating with TCPM, including CC management, PD TX/RX, IRQ handling, optional extcon-based current limit probing, and debug logging.
- **Key symbols/config:** `struct fusb302_chip` holds TCPM callbacks, VBUS regulator, IRQ/workqueue state, CC state, and optional debugfs log buffer. The file implements the `tcpc_dev` callback surface directly (`set_cc`, `get_cc`, `set_vconn`, `set_vbus`, `set_pd_rx`, `pd_transmit`, `start_toggling`, etc.). `fusb302_irq_work()` is the central interrupt decoder for CC changes, toggling completion, VBUS, and PD events.
- **Dependencies/integration:** Uses SMBus byte/block I/O rather than regmap, the TCPM core, regulator framework, optional extcon charger detection, optional debugfs, and optional DRM DP HPD bridge creation from the connector fwnode.
- **Risks:** Considerable state is software-maintained and synchronized manually with `mutex`, spinlock, delayed work, and workqueue; ordering bugs would be easy here. PD message parsing/transmit is token-based and chip-specific. Audio accessory is explicitly unsupported in TOGDONE handling.
- **Study notes:** If the platform lacks a `connector` child node, the driver synthesizes one with a software fwnode and default source/sink PDOs. Suspend/resume only gates IRQ work; no deep chip re-init is done there.

## `sources/bpf-next/drivers/usb/typec/tcpm/fusb302_reg.h`
- **Purpose:** Register map and token definitions for FUSB302.
- **Key symbols/config:** Defines all register offsets, bit masks, toggle states, FIFO tokens, and interrupt/status bits used by `fusb302.c`.
- **Dependencies/integration:** Shared only by the FUSB302 driver in this subset.
- **Risks:** Several mask constants are raw numeric fields rather than `GENMASK`, so callers must know exact encoding rules. Misuse here would directly corrupt low-level controller behavior.
- **Study notes:** This header is essential for following the tokenized PD FIFO protocol implemented in `fusb302_pd_send_message()` / `fusb302_pd_read_message()`.

## `sources/bpf-next/drivers/usb/typec/tcpm/maxim_contaminant.c`
- **Purpose:** Maxim-specific contaminant detection helper that reduces false wakeups / bad connections by probing CC/SBU resistance and switching between dry-detection and normal toggling modes.
- **Key symbols/config:** `max_contaminant_detect_contaminant()` performs the full probe: force role state, read ADC-derived resistances on CC/SBU, inspect comparators, then classify as `NOT_DETECTED`, `DETECTED`, or `SINK`. `max_contaminant_is_contaminant()` is the external policy entry point used during CC handling.
- **Dependencies/integration:** Depends on Maxim vendor TCPCI registers from `tcpci_maxim.h`, regmap access helpers, and a `struct max_tcpci_chip` embedding generic TCPCI state.
- **Risks:** Detection thresholds are fixed (`1000 kOhm` on CC/SBU) and timing-sensitive (`msleep`, `usleep_range`). The code rewrites `TCPC_ROLE_CTRL` during probing and restoration; failures can leave altered controller state.
- **Study notes:** The module is not a generic TCPM feature; it is a vendor sidecar that augments Maxim TCPCI behavior with wet-port heuristics.

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/Makefile`
- **Purpose:** Build rules for Qualcomm PMIC TCPM support.
- **Key symbols/config:** Builds `qcom_pmic_tcpm.o` from `qcom_pmic_typec.o`, `qcom_pmic_typec_port.o`, `qcom_pmic_typec_pdphy.o`, and `qcom_pmic_typec_pdphy_stub.o`.
- **Dependencies/integration:** Enabled only under `CONFIG_TYPEC_QCOM_PMIC` from the parent Makefile/Kconfig.
- **Risks:** The stub PDPHY is always linked in, so runtime capability depends on compatible/match data rather than build-time separation.
- **Study notes:** This submodule is split cleanly into top-level orchestration, port-side CC/VBUS handling, and PD PHY handling.

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.c`
- **Purpose:** Top-level platform driver that composes Qualcomm PMIC Type-C port logic and optional PD PHY into one `tcpc_dev` for TCPM.
- **Key symbols/config:** `struct pmic_typec_resources` selects platform-specific `port_res` and optional `pdphy_res`. Probe fetches parent regmap, reads per-block base addresses from the `reg` property, initializes port and PDPHY sub-blocks, creates a DP HPD bridge from the connector node, registers with TCPM, then starts port and PDPHY backends.
- **Dependencies/integration:** Integrates subdrivers from `qcom_pmic_typec_port.*` and `qcom_pmic_typec_pdphy.*`, depends on `drm_dp_hpd_bridge`, `tcpm_register_port()`, and firmware child node `"connector"`.
- **Risks:** Start/stop ordering matters: probe registers the TCPM port before calling `port_start` and `pdphy_start`, and error paths unwind these in stages. Devices without a PD PHY rely on stub behavior, so PD support is effectively emulated as success/no-op.
- **Study notes:** `pm8150b` uses both port and PD PHY resources; `pmi632` uses only the port block.

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec.h`
- **Purpose:** Shared internal state for the Qualcomm PMIC TCPM implementation.
- **Key symbols/config:** `struct pmic_typec` owns the exported `tcpc_dev`, bound `tcpm_port`, pointers to port/PDPHY subobjects, and function pointers for `*_start`/`*_stop`.
- **Dependencies/integration:** Used as the glue object passed through all Qualcomm PMIC TCPM layers.
- **Risks:** The whole implementation depends on correctly populating callback pointers during sub-probe.
- **Study notes:** `tcpc_to_tcpm()` is the central downcast used by callback implementations.

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.c`
- **Purpose:** Qualcomm PMIC PD PHY backend for TCPM, handling PD message formatting, transmission, RX buffering, and PHY IRQs.
- **Key symbols/config:** `struct pmic_typec_pdphy` stores regmap/base, VDD regulator, IRQ descriptors, work items, and a spinlock for register atomicity. `qcom_pmic_typec_pdphy_pd_transmit_payload()` writes header/payload into PHY buffers and arms transmit with revision-dependent retry count. `qcom_pmic_typec_pdphy_pd_receive()` reads the RX buffer and hands a `pd_message` to TCPM.
- **Dependencies/integration:** Uses raw regmap register blocks, TCPM callbacks (`tcpm_pd_receive`, `tcpm_pd_transmit_complete`, `tcpm_pd_hard_reset`), and separate named platform IRQs for signal/message events.
- **Risks:** TX/RX paths are sensitive to hardware register sequencing; the code explicitly checks for pending RX ownership before TX and uses readback delays when clearing TX control. The IRQ handler ignores some declared virtual IRQs except for logging or no-op, so hardware events outside the handled set may be lost.
- **Study notes:** `pmic_typec_pdphy_reset()` disables then re-enables the PHY around a short sleep, and `start()` only enables IRQs after reset/enable succeeds.

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.h`
- **Purpose:** Resource and API declarations for Qualcomm PMIC PD PHY backends.
- **Key symbols/config:** Defines `PMIC_PDPHY_MAX_IRQS`, `pmic_typec_pdphy_irq_params`, and `pmic_typec_pdphy_resources`, plus probe prototypes and the exported `pm8150b_pdphy_res`.
- **Dependencies/integration:** Consumed by both the real PD PHY implementation and the stub.
- **Risks:** `irq_name` is mutable `char *`, though these are used as static strings in visible code.
- **Study notes:** The header makes the platform resource layout explicit: a fixed-size array of named IRQ descriptors.

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy_stub.c`
- **Purpose:** No-op PD PHY backend for Qualcomm PMIC variants lacking real PD PHY hardware.
- **Key symbols/config:** All `tcpc_dev` hooks (`pd_transmit`, `set_pd_rx`, `set_roles`) log and return success; `start`/`stop` are empty.
- **Dependencies/integration:** Installed by `qcom_pmic_typec.c` when match data has no `pdphy_res`.
- **Risks:** This reports PD operations as successful without actual transport, so it is only appropriate where higher layers will not depend on real PD exchange.
- **Study notes:** The file exists to keep the top-level composition model uniform across PMIC variants.

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.c`
- **Purpose:** Qualcomm PMIC Type-C port backend implementing CC/VBUS/VCONN control and IRQ-driven state change reporting for TCPM.
- **Key symbols/config:** `struct pmic_typec_port` holds regulator-backed VBUS state, CC debounce state, IRQ metadata, and a register lock. `qcom_pmic_typec_port_get_cc()` decodes attached-role status from `TYPEC_MISC_STATUS_REG` plus source/sink-specific status registers. `qcom_pmic_typec_port_set_vbus()` toggles a regulator and waits for vSafe0V/vSafe5V via `regmap_read_poll_timeout()`.
- **Dependencies/integration:** Uses Qualcomm PMIC register blocks through regmap, a `vdd-vbus` regulator, delayed work for a 2 ms CC debounce, and multiple named platform IRQs to notify TCPM via `tcpm_cc_change()` / `tcpm_vbus_change()`.
- **Risks:** `set_cc()` mostly programs source current or sink-only mode bookkeeping, but visible code never writes the computed `mode` into `TYPEC_MODE_CFG_REG`; actual role transitions are instead done by `start_toggling()`, so `set_cc()` semantics are easy to misread. CC handling returns `-EBUSY` while debouncing, which higher layers must tolerate.
- **Study notes:** Start-up configures interrupt enables, forces `EN_TRY_SNK`, configures software VCONN control, and sets exit-state thresholds. Polarity changes are intentionally delegated elsewhere (`phy-qcom-qmp.c` comment).

## `sources/bpf-next/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.h`
- **Purpose:** Resource declaration header for the Qualcomm PMIC Type-C port block.
- **Key symbols/config:** Defines `PMIC_TYPEC_MAX_IRQS`, `pmic_typec_port_irq_params`, `pmic_typec_port_resources`, and the `pm8150b_port_res` export.
- **Dependencies/integration:** Used by the top-level Qualcomm PMIC driver and the port backend.
- **Risks:** Like the PD PHY header, it exposes IRQ-name/resource layout directly as C data.
- **Study notes:** This header is mostly static metadata shape plus the probe prototype.

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpci.c`
- **Purpose:** Generic TCPCI transport layer that wraps a compliant TCPC device in a `tcpc_dev` for TCPM, handling register protocol, IRQ decoding, and optional vendor hooks.
- **Key symbols/config:** `struct tcpci` stores `regmap`, alert mask, `tcpc_dev`, vendor `tcpci_data`, and optional orientation GPIO. Core callbacks include `tcpci_set_cc`, `tcpci_get_cc`, `tcpci_set_polarity`, `tcpci_set_vconn`, `tcpci_set_vbus`, `tcpci_set_pd_rx`, `tcpci_pd_transmit`, and `tcpci_start_toggling`. `tcpci_irq()` is the common alert handler: it loops until no unmasked alerts remain, dispatching CC/VBUS/RX/TX/hard-reset events to TCPM.
- **Dependencies/integration:** Depends heavily on `<linux/usb/tcpci.h>` register definitions and on optional vendor hooks in `struct tcpci_data` for non-standard behaviors such as contaminant checks, VBUS control, DRP toggling, FRS, orientation, and auto-discharge policy.
- **Risks:** This layer mixes generic TCPCI behavior with vendor escape hatches; correctness depends on each vendor hook obeying TCPCI expectations. Some behaviors are spec-version sensitive, such as transmit retry count and auto-discharge threshold computation.
- **Study notes:** Probe disables alerts before IRQ registration, optionally falls back to a GPIO if standard orientation output is unsupported, registers the TCPM port, then enables alerts last. `tcpci_register_port()` is also exported for vendor drivers building on the common core.

## `sources/bpf-next/drivers/usb/typec/tcpm/tcpci_maxim.h`
- **Purpose:** Maxim TCPCI vendor header shared by the Maxim-specific contaminant logic and likely its core driver.
- **Key symbols/config:** Defines vendor register addresses/bitfields for CC comparator/ADC/wet detection features, `enum contamiant_state`, and `struct max_tcpci_chip` that embeds `tcpci_data` plus Maxim-specific runtime state like `contaminant_state` and `veto_vconn_swap`.
- **Dependencies/integration:** Provides small inline raw regmap helpers and declares `max_contaminant_is_contaminant()`.
- **Risks:** The enum name is misspelled as `contamiant_state`; harmless in C, but notable when searching. The header assumes a specific embedding relationship between Maxim code and generic TCPCI state.
- **Study notes:** This file is the contract between generic-looking Maxim helpers and the underlying vendor driver implementation.
