## `sources/bpf-next/include/linux/usb/gadget.h`
- Purpose: core public header for the USB gadget/device-side stack; defines endpoint/request abstractions, gadget controller ops, gadget driver registration, descriptor helpers, DMA mapping helpers, and UDC-facing utility APIs.
- Important symbols: `struct usb_request`, `struct usb_ep_ops`, `struct usb_ep`, `struct usb_gadget_ops`, `struct usb_gadget`, `struct usb_gadget_driver`; helpers like `usb_ep_queue()`, `usb_gadget_connect()`, `usb_ep_align[_maybe]()`, `gadget_is_*()`, descriptor copy/free helpers, and DMA map/unmap wrappers.
- Dependencies/integration: pulls in device-model, list, workqueue, configfs, scatterlist, and USB chapter-9 types; it is the contract between gadget function drivers and hardware-specific UDC drivers, with many APIs compiled to no-op stubs when `CONFIG_USB_GADGET` or `CONFIG_HAS_DMA` is off.
- Risks/study notes: many callbacks are interrupt-context/non-sleeping; `usb_request` ownership is subtle (`complete` runs with IRQs disabled, `free_usb_request()` also frees `req->buf`); quirk bits in `usb_gadget` materially change buffer alignment, stall, altsetting, and ZLP behavior.

## `sources/bpf-next/include/linux/usb/gadget_configfs.h`
- Purpose: macro helpers for gadget configfs string/config group plumbing rather than a standalone API.
- Important symbols: `GS_STRINGS_R/W/RW`, `USB_CONFIG_STRING_RW_OPS`, `USB_CONFIG_STRINGS_LANG`; these generate configfs attribute handlers and language-group creation/drop logic.
- Dependencies/integration: depends on `configfs`, caller-provided `to_<type>()`, release callbacks, attribute arrays, `usb_string_copy()`, `check_user_usb_string()`, and container layout with `strings_group`/`string_list`.
- Risks/study notes: heavy macro metaprogramming hides control flow and type requirements; language creation enforces uniqueness and `MAX_USB_STRING_LANGS`, returning `ERR_PTR()` on failure, so callers need standard configfs error handling.

## `sources/bpf-next/include/linux/usb/hcd.h`
- Purpose: main internal header for USB host controller drivers; defines `usb_hcd`, `hc_driver`, HCD lifecycle, URB submission/giveback, root-hub support, bandwidth accounting, and usbmon hooks.
- Important symbols: `struct usb_hcd`, `struct hc_driver`, `struct giveback_urb_bh`, HCD flag/state macros, PID constants, TT structures, hub-class request encodings, bus-time macros, and exported helpers like `usb_add_hcd()`, `usb_hcd_submit_urb()`, `usb_hcd_map_urb_for_dma()`.
- Dependencies/integration: tightly coupled to usbcore internals, PM, PCI/platform glue, DMA pools, root-hub emulation, and usbmon; HCD drivers populate `hc_driver` and store private state in `hcd_priv[]`.
- Risks/study notes: the API mixes host lifecycle, DMA, PM, and bandwidth scheduling, so callback ordering matters; many flags are atomic-bit managed, some interfaces are optional per controller generation, and fallback stubs under config guards can silently disable functionality.

## `sources/bpf-next/include/linux/usb/input.h`
- Purpose: tiny bridge helper from `struct usb_device` descriptors to Linux input subsystem IDs.
- Important symbols: `usb_to_input_id()` copies vendor/product/bcdDevice into `struct input_id` with `BUS_USB`.
- Dependencies/integration: depends on `<linux/usb.h>`, `<linux/input.h>`, and endian helpers; intended for USB input drivers when registering input devices.
- Risks/study notes: no validation or quirks handling; it assumes the USB device descriptor is already available and uses raw descriptor fields only.

## `sources/bpf-next/include/linux/usb/iowarrior.h`
- Purpose: userspace ABI header for the IOWarrior USB character driver.
- Important symbols: ioctl numbers `IOW_WRITE`, `IOW_READ`, `IOW_GETINFO`; ABI struct `struct iowarrior_info`.
- Dependencies/integration: meant to stay stable across kernel/userspace boundaries; uses `_IOW/_IOR` and fixed-width integer fields.
- Risks/study notes: comments show backward-compatibility intent with old 2.4 userspace; `serial[9]` is fixed-size, so consumers must not assume NUL-termination beyond what the driver provides.

## `sources/bpf-next/include/linux/usb/irda.h`
- Purpose: protocol/descriptor definitions for USB IrDA bridge devices.
- Important symbols: class/subclass request constants, capability bitmaps for data size/window/turnaround/baud/BOFs, packed `struct usb_irda_cs_descriptor`, and inbound/outbound header formats.
- Dependencies/integration: shared by USB IrDA class drivers parsing class-specific descriptors and interpreting framing/status bytes.
- Risks/study notes: many fields are bit-encoded capability masks rather than scalar values; packed/on-wire structs and speed/BOF nibble semantics are easy to misread without the IrDA USB spec nearby.

## `sources/bpf-next/include/linux/usb/isp116x.h`
- Purpose: platform-data contract for the ISP116x host controller driver.
- Important symbols: `struct isp116x_platform_data` with board wiring flags and a timing-sensitive `delay()` callback.
- Dependencies/integration: board/platform code populates this in `platform_data`; the HCD uses it for resistor/interrupt/overcurrent/wakeup policy and bus timing gaps.
- Risks/study notes: the delay callback is not optional in practice for timing-sensitive hardware; comments encode electrical/access constraints that are not enforced by types.

## `sources/bpf-next/include/linux/usb/isp1301.h`
- Purpose: register and bit definitions for the NXP ISP1301 USB transceiver plus one lookup helper.
- Important symbols: I2C register offsets, mode/OTG/interrupt bit masks, `ISP1301_I2C_REG_CLEAR_ADDR`, and `isp1301_get_client()`.
- Dependencies/integration: used by drivers that manipulate the transceiver over I2C and possibly locate it from DT via `device_node`.
- Risks/study notes: register interface uses “read/set/+1 clear” conventions that callers must honor; only declarations are present, so sequencing and lifetime rules live elsewhere.

## `sources/bpf-next/include/linux/usb/ljca.h`
- Purpose: API surface for Intel LJCA USB adapter subclients exposed via the auxiliary bus.
- Important symbols: `struct ljca_client`, event callback typedef `ljca_event_cb_t`, info structs for GPIO/I2C/SPI subdevices, and transfer/event registration APIs.
- Dependencies/integration: sits between a parent LJCA adapter driver and per-function auxiliary drivers; uses `auxiliary_device`, lists, spinlocks, and bitmap helpers.
- Risks/study notes: event callbacks run in interrupt context and event payload lifetime ends at callback return; `ljca_transfer()` length semantics are asymmetric and callers must size `ibuf` correctly.

## `sources/bpf-next/include/linux/usb/m66592.h`
- Purpose: board/platform configuration for the Renesas M66592 controller.
- Important symbols: XTAL selector constants and `struct m66592_platdata` with chip placement, endianness, crystal, voltage interface, and write-strobe wiring flags.
- Dependencies/integration: consumed by platform-era M66592 driver initialization.
- Risks/study notes: several fields are only meaningful for external-controller mode; the compact bitfield encoding makes invalid combinations easy to create in board code.

## `sources/bpf-next/include/linux/usb/mctp-usb.h`
- Purpose: common protocol definitions for the MCTP-over-USB transport binding.
- Important symbols: packed `struct mctp_usb_hdr` and transport constants `MCTP_USB_XFER_SIZE`, `MCTP_USB_BTU`, MTU min/max, and DMTF vendor ID.
- Dependencies/integration: shared between host and gadget implementations handling MCTP framing over USB bulk transfers.
- Risks/study notes: `len` is only one byte, so `MCTP_USB_MTU_MAX` is derived from `U8_MAX - sizeof(header)`; endianness of `id` is explicit big-endian.

## `sources/bpf-next/include/linux/usb/midi-v2.h`
- Purpose: USB MIDI 2.0 descriptor definitions layered on top of existing MIDI 1.0 support.
- Important symbols: descriptor subtype/revision constants, `struct usb_ms20_endpoint_descriptor`, `DECLARE_USB_MS20_ENDPOINT_DESCRIPTOR(n)`, and group terminal block descriptor structs.
- Dependencies/integration: includes `<linux/usb/midi.h>`; used by gadget/host MIDI code that builds or parses MIDI 2.0 class-specific descriptors.
- Risks/study notes: several comments explicitly reuse MIDI 1.0 semantics; variable-length endpoint descriptors require careful size calculation with `USB_DT_MS20_ENDPOINT_SIZE(n)`.

## `sources/bpf-next/include/linux/usb/musb-ux500.h`
- Purpose: small UX500-specific status enum for MUSB VBUS/ID/charger state reporting.
- Important symbols: `enum ux500_musb_vbus_id_status`.
- Dependencies/integration: likely consumed by UX500 board/driver glue around the generic MUSB core.
- Risks/study notes: enum values encode workflow states like `PREPARE`/`CLEAN` in addition to electrical states, so it is not a pure hardware-status enum.

## `sources/bpf-next/include/linux/usb/musb.h`
- Purpose: platform and FIFO configuration interface for the Mentor/Inventra MUSB dual-role controller.
- Important symbols: `enum musb_mode`, FIFO style/buffer mode enums, `struct musb_fifo_cfg`, `struct musb_hdrc_config`, `struct musb_hdrc_platform_data`, `musb_mailbox()`, and TUSB6010 clock constants.
- Dependencies/integration: board code provides FIFO topology, VBUS/power hooks, clock name, and platform ops; core driver uses these to configure host/peripheral/OTG behavior.
- Risks/study notes: endpoint FIFO sizing/layout is hardware-critical; some fields are deprecated (`dyn_fifo`), some only apply to host/OTG or external VBUS, and the config stub for `musb_mailbox()` hides missing `CONFIG_USB_MUSB_HDRC`.

## `sources/bpf-next/include/linux/usb/net2280.h`
- Purpose: memory-mapped register layout and bit definitions for the NetChip 2280/related PCI USB device controller.
- Important symbols: packed register structs `net2280_regs`, `net2280_usb_regs`, `net2280_pci_regs`, `net2280_dma_regs`, `net2280_dep_regs`, `net2280_ep_regs`, plus hundreds of bit-position macros.
- Dependencies/integration: low-level gadget driver code maps BAR0 and accesses these structs with `readl/writel`; comments document BAR offsets and grouping.
- Risks/study notes: macro namespace is flat and repetitive, so collisions/reuse across register blocks are easy to mishandle; many definitions are bit positions rather than masks, so callers must shift correctly.

## `sources/bpf-next/include/linux/usb/of.h`
- Purpose: Open Firmware / device-tree helper API for USB role, OTG caps, PHY mode, and per-port/interface node discovery.
- Important symbols: `of_usb_get_dr_mode_by_phy()`, `of_usb_host_tpl_support()`, `of_usb_update_otg_caps()`, `usb_of_get_*_node()`, `usb_of_has_combined_node()`, `of_usb_get_phy_mode()`.
- Dependencies/integration: bridges generic USB code with OF-described hardware topology; when `CONFIG_OF` or `CONFIG_USB_SUPPORT` is off, functions degrade to fixed unknown/false/NULL results.
- Risks/study notes: the stubbed fallbacks are safe for compilation but can mask missing firmware integration paths; several APIs return nodes/devices whose reference/lifetime rules are not visible here.

## `sources/bpf-next/include/linux/usb/ohci_pdriver.h`
- Purpose: generic OHCI platform-data definition for non-PCI OHCI controllers.
- Important symbols: `struct usb_ohci_pdata` with endianness quirks, port count, and power management hooks.
- Dependencies/integration: platform drivers pass this into generic OHCI code to activate hardware-specific workarounds and power sequencing.
- Risks/study notes: the comments make clear these are mostly workaround toggles; incorrect endianness or `no_big_frame_no` settings would break register/descriptor interpretation badly.

## `sources/bpf-next/include/linux/usb/onboard_dev.h`
- Purpose: optional helper API for creating platform devices associated with onboard USB children.
- Important symbols: `onboard_dev_create_pdevs()` and `onboard_dev_destroy_pdevs()`.
- Dependencies/integration: used by USB core/host code when `CONFIG_USB_ONBOARD_DEV` is enabled; otherwise compiled as empty inline stubs.
- Risks/study notes: the API surface is tiny, so most behavior is elsewhere; the no-op stubs mean callers must tolerate “feature absent” without explicit failure.

## `sources/bpf-next/include/linux/usb/otg-fsm.h`
- Purpose: OTG finite-state-machine interface and helper wrappers implementing OTG state inputs/outputs/timers.
- Important symbols: `struct otg_fsm`, `struct otg_fsm_ops`, timer enum `otg_fsm_timer`, protocol constants, and inline action helpers like `otg_drv_vbus()`, `otg_start_host()`, `otg_add_timer()`, plus `otg_statemachine()`.
- Dependencies/integration: coordinates OTG controller, host, and gadget roles through callback ops and a linked `struct usb_otg`; uses mutex and delayed work.
- Risks/study notes: many fields mirror spec language directly and are state-machine inputs, not generic status; helpers mutate cached output flags before invoking ops, so side effects and state coherence matter.

## `sources/bpf-next/include/linux/usb/otg.h`
- Purpose: higher-level OTG abstraction shared between host, gadget, and PHY/controller code.
- Important symbols: `struct usb_otg`, `struct usb_otg_caps`, inline wrappers `otg_start_hnp()`, `otg_set_vbus()`, `otg_set_host()`, `otg_set_peripheral()`, `otg_start_srp()`, and `enum usb_dr_mode`.
- Dependencies/integration: links generic PHY (`struct phy`/`usb_phy`), host bus, and gadget objects; exports role-mode queries like `usb_get_dr_mode()`.
- Risks/study notes: wrappers return `-ENOTSUPP` when callbacks are absent, so callers must distinguish unsupported from runtime failure; this header is policy-light and mostly declarative.

## `sources/bpf-next/include/linux/usb/pd.h`
- Purpose: central USB Power Delivery protocol definitions, on-wire structs, PDO/RDO constructors/parsers, timing constants, and optional Type-C class registration APIs.
- Important symbols: PD control/data/extended message enums, `PD_HEADER*` and `PD_EXT_HDR*` encoders/decoders, `struct pd_message`, PDO/APDO/RDO construction macros, helper decoders like `pdo_type()`/`rdo_index()`, and PD timing constants.
- Dependencies/integration: depends on Type-C roles/types and bitfield helpers; used by TCPM/TCPCI and any PD-capable controller or subsystem code.
- Risks/study notes: this file mixes spec constants, wire structs, and convenience math; unit conversions are embedded in macros, and one helper appears suspect by inspection: `pdo_epr_avs_apdo_max_voltage_mv()` reads `PDO_EPR_AVS_APDO_MIN_VOLT` rather than `MAX_VOLT`.

## `sources/bpf-next/include/linux/usb/pd_ado.h`
- Purpose: helpers for decoding USB PD Alert Data Objects.
- Important symbols: ADO type/field shifts and masks, event-type bits, and decoders `usb_pd_ado_type()`, `usb_pd_ado_fixed_batt()`, `usb_pd_ado_hot_swap_batt()`.
- Dependencies/integration: complements `pd.h`; used when processing PD alert messages.
- Risks/study notes: minimal API, but semantics are bitfield-level only; callers still need spec context to interpret composite alert meanings.

## `sources/bpf-next/include/linux/usb/pd_bdo.h`
- Purpose: BIST Data Object mode constants for PD compliance/test operations.
- Important symbols: `BDO_MODE_*` encodings and `BDO_MODE_MASK()`.
- Dependencies/integration: small extension to PD support, likely consumed by policy/test code.
- Risks/study notes: no parsing helpers or validation; purely constant definitions.

## `sources/bpf-next/include/linux/usb/pd_ext_sdb.h`
- Purpose: definitions for the PD Status Data Block extended message.
- Important symbols: `enum usb_pd_ext_sdb_fields` field indices and event flag bits like `USB_PD_EXT_SDB_EVENT_OCP`.
- Dependencies/integration: complements PD extended-message parsing.
- Risks/study notes: fields are index-based, not bit offsets into a packed struct, so correct use depends on how the payload is marshaled elsewhere.

## `sources/bpf-next/include/linux/usb/pd_vdo.h`
- Purpose: large set of Vendor Defined Object / Structured VDM encodings for USB PD identity, SVID, cable, AMA, VPD, and related discovery flows.
- Important symbols: `VDO()` header builder, command constants, ID Header/Product/Cable/AMA/VPD constructors, parser macros like `PD_VDO_CMD()`, `PD_IDH_*`, `VDO_SVID()`, and VDM timeout constants.
- Dependencies/integration: layered on `pd.h` and `bitfield.h`; used by Type-C alternate mode and cable identity discovery code.
- Risks/study notes: many encodings differ by PD revision and SOP target, so using the wrong constructor/parser for cable vs UFP/DFP objects is an easy integration bug.

## `sources/bpf-next/include/linux/usb/phy.h`
- Purpose: legacy/generic USB PHY abstraction spanning OTG state, charger detection, notifier delivery, low-level register I/O helpers, and PHY registration/get APIs.
- Important symbols: `enum usb_phy_interface`, `enum usb_phy_events`, `enum usb_otg_state`, `struct usb_phy_io_ops`, `struct usb_phy`, and helpers like `usb_phy_init()`, `usb_phy_set_power()`, `usb_get_phy()`, notifier registration, and type-string conversion.
- Dependencies/integration: bridges controllers, extcon, charger detection, DT lookup, and OTG; many functions are config-guarded behind `CONFIG_USB_PHY`.
- Risks/study notes: this is an older abstraction coexisting with newer generic PHY/typec frameworks; no-op/ERR_PTR stubs under config guards make runtime feature detection important.

## `sources/bpf-next/include/linux/usb/phy_companion.h`
- Purpose: very small abstraction for a PHY “companion” that handles VBUS and SRP-related comparator functionality.
- Important symbols: `struct phy_companion` with `set_vbus()` and `start_srp()` callbacks.
- Dependencies/integration: includes `otg.h`; intended for drivers that split USB PHY/transceiver duties across multiple blocks.
- Risks/study notes: interface is intentionally tiny and does not model lifetime/state; all policy remains in higher layers.

## `sources/bpf-next/include/linux/usb/quirks.h`
- Purpose: bit definitions for whole-device USB quirks used by usbcore.
- Important symbols: `USB_QUIRK_*` bits covering descriptor handling, reset/resume behavior, interval interpretation, LPM/BOS limits, wakeup issues, endpoint ignore, and similar exceptions.
- Dependencies/integration: quirk tables elsewhere set these bits on `usb_device` instances; core and drivers test them to alter generic behavior.
- Risks/study notes: the header is stable but behavior is distributed; several quirks encode protocol-spec deviations that materially affect enumeration and PM.

## `sources/bpf-next/include/linux/usb/r8152.h`
- Purpose: small Realtek RTL8152-family helper/ABI header.
- Important symbols: vendor request constants, byte-enable masks, MCU type selectors, vendor IDs for branded devices, and optional `rtl8152_get_version()` declaration.
- Dependencies/integration: shared with drivers wanting lightweight access to the RTL8152 USB NIC implementation details.
- Risks/study notes: `rtl8152_get_version()` only exists when `CONFIG_USB_RTL8152` is reachable; otherwise consumers must compile out usage.

## `sources/bpf-next/include/linux/usb/r8a66597.h`
- Purpose: Renesas R8A66597 platform-data plus an extensive hardware register/bit definition map for the controller and its SUDMAC.
- Important symbols: `struct r8a66597_platdata`, dozens of register offsets (`SYSCFG0`, `PIPECFG`, `DEVADDx`, etc.), and detailed bit masks for FIFO, pipe, interrupt, and DMA control/status.
- Dependencies/integration: low-level host/gadget driver code uses these definitions to program the controller directly; platform code provides board-specific electrical/timing configuration.
- Risks/study notes: large flat register namespace with reused short macro names like `BSTS`, `PID`, `MAXP`; careful scope/context is required when reading or modifying code using this header.

## `sources/bpf-next/include/linux/usb/renesas_usbhs.h`
- Purpose: platform integration contract for the Renesas USBHS driver family, covering callbacks, pipe layout, DMA channels, and controller capabilities.
- Important symbols: module-role enum (`USBHS_HOST`/`USBHS_GADGET`), `struct renesas_usbhs_platform_callback`, `struct renesas_usbhs_driver_pipe_config`, `struct renesas_usbhs_driver_param`, `struct renesas_usbhs_platform_info`, and `RENESAS_USBHS_PIPE()`.
- Dependencies/integration: platform code fills callback hooks for power, PHY reset, ID/VBUS sensing, and extcon notifications; driver code consumes pipe config, DMA IDs, and feature flags.
- Risks/study notes: several fields are optional and chip-specific; pipe configuration and FIFO sizing are central to correct endpoint behavior, while DMA channel direction comments imply hard requirements not enforced by types.

## `sources/bpf-next/include/linux/usb/rndis_host.h`
- Purpose: host-side RNDIS protocol definitions and helper prototypes for USB networking drivers.
- Important symbols: packed RNDIS message structs (`rndis_init`, `rndis_query`, `rndis_set`, data header, keepalive, etc.), control buffer/timeout constants, default packet filter, driver-info flags, and helpers like `rndis_command()` and `generic_rndis_bind()`.
- Dependencies/integration: used by `usbnet`-style host drivers speaking Microsoft RNDIS over CDC encapsulated control transfers and bulk data.
- Risks/study notes: the wire structs are explicitly packed and offset-based; comments note implementation quirks and mismatch between spec timeout and practical behavior.

## `sources/bpf-next/include/linux/usb/role.h`
- Purpose: generic USB role-switch framework API.
- Important symbols: `enum usb_role`, opaque `struct usb_role_switch`, callback typedefs, `struct usb_role_switch_desc`, and registration/get/set helpers such as `usb_role_switch_register()` and `usb_role_switch_set_role()`.
- Dependencies/integration: connects connector/firmware topology with host-port and UDC devices; users of the framework can optionally expose sysfs userspace control.
- Risks/study notes: registration requires the caller to manage referenced `usb2_port`/`usb3_port`/`udc` lifetimes; stubs under `CONFIG_USB_ROLE_SWITCH` disabled return success-like defaults or `ERR_PTR(-ENODEV)` depending on API.

## `sources/bpf-next/include/linux/usb/rzv2m_usb3drd.h`
- Purpose: tiny Renesas RZ/V2M USB3 dual-role helper header.
- Important symbols: `struct rzv2m_usb3drd` and `rzv2m_usb3drd_reset()`.
- Dependencies/integration: used by the RZ/V2M USB3 DRD driver to share controller state/reset wiring.
- Risks/study notes: the public struct exposes MMIO/reset members directly; reset helper compiles to a no-op when the config option is absent.

## `sources/bpf-next/include/linux/usb/serial.h`
- Purpose: core public header for the usb-serial subsystem, defining per-port/per-device state, driver callbacks, generic helpers, console integration, and registration macros.
- Important symbols: `struct usb_serial_port`, `struct usb_serial`, `struct usb_serial_driver`, endpoint summary struct, generic helpers like `usb_serial_generic_open()`, registration helpers, and `module_usb_serial_driver()`.
- Dependencies/integration: bridges USB, TTY, PM, kfifo, workqueues, and driver model; individual usb-serial drivers plug into this API and can override generic bulk/interrupt handlers.
- Risks/study notes: lifecycle is nontrivial because devices may have siblings, dynamic port counts, multiple URBs, and console/sysrq special cases; callback contracts differ between tty-layer, console, and USB completion contexts.

## `sources/bpf-next/include/linux/usb/sl811.h`
- Purpose: platform-data definition for the SL811 host controller.
- Important symbols: `struct sl811_platform_data` with wakeup capability, power budget/timing, and board hooks for VBUS power and reset.
- Dependencies/integration: board code supplies this to the `sl811-hcd` platform driver.
- Risks/study notes: comments imply additional optional board services that are not formalized here; power/timing values are encoded in half-units (`msec/2`, `mA/2`).

## `sources/bpf-next/include/linux/usb/storage.h`
- Purpose: USB Mass Storage class/protocol constants and bulk-only transport wire structs.
- Important symbols: subclass/protocol codes, `struct bulk_cb_wrap`, `struct bulk_cs_wrap`, BOT signatures/status codes, reset/get-max-lun requests, and `US_BULK_MAX_LUN_LIMIT`.
- Dependencies/integration: shared by storage-class drivers implementing BOT/UAS or vendor-specific transport dispatch.
- Risks/study notes: BOT structures are exact on-wire layouts; `Lun` is only 4 bits meaningful despite being a byte field, and signatures/status must be validated strictly.

## `sources/bpf-next/include/linux/usb/tcpci.h`
- Purpose: register-level definitions and glue API for TCPCI-compliant USB Type-C Port Controllers.
- Important symbols: TCPC register offsets/bitfields, `struct tcpci_data`, registration/IRQ helpers, `tcpci_get_tcpm_port()`, and `tcpci_to_typec_cc()`.
- Dependencies/integration: sits between regmap-backed chip drivers and the higher-level TCPM policy engine; `tcpci_data` lets chip drivers override or extend standard TCPCI behavior.
- Risks/study notes: the header mixes pure register definitions with framework callbacks; several features are optional by capability bit or callback, so implementations must match hardware quirks carefully.

## `sources/bpf-next/include/linux/usb/tcpm.h`
- Purpose: Type-C Port Manager interface defining CC states, transmit enums, TCPC callback contract, and event injection APIs into the policy engine.
- Important symbols: `enum typec_cc_status`, `enum typec_cc_polarity`, PD transmit status/type enums, mux-state flags, `struct tcpc_dev`, and lifecycle/event functions like `tcpm_register_port()`, `tcpm_vbus_change()`, `tcpm_pd_receive()`.
- Dependencies/integration: higher-level policy layer atop TCPCI or custom TCPC drivers; depends on Type-C core and `pd.h`.
- Risks/study notes: callback surface is large and stateful, covering CC, VBUS, VCONN, roles, toggling, PD TX/RX, FRS, and contaminant handling; partial implementations must return sensible errors and honor timing/role expectations.

## `sources/bpf-next/include/linux/usb/tegra_usb_phy.h`
- Purpose: Tegra-specific USB PHY state/configuration definitions covering SoC quirks, UTMIP tuning, and runtime PHY object state.
- Important symbols: `struct tegra_phy_soc_config`, `struct tegra_utmip_config`, `enum tegra_usb_phy_port_speed`, and `struct tegra_usb_phy`.
- Dependencies/integration: used by Tegra USB PHY/controller code to manage clocks, resets, regulators, PMC regmap access, OTG mode, ULPI linkage, and wake handling.
- Risks/study notes: much of the behavior is encoded as SoC capability booleans rather than generic abstractions; the runtime struct is broad and couples PHY state tightly to Tegra clock/reset/power plumbing.
