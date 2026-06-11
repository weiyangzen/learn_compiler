## `sources/bpf-next/drivers/usb/chipidea/udc.c`
Purpose: main ChipIdea USB Device Controller driver implementing gadget-side endpoint management, transfer descriptor programming, control-transfer handling, IRQ handling, and gadget registration/lifecycle.

Important symbols/configuration:
- Hardware helpers: `hw_device_state`, `hw_ep_flush`, `hw_ep_enable/disable`, `hw_ep_prime`, `hw_ep_set_halt`, `hw_usb_reset`, `hw_usb_set_address`.
- Transfer descriptor pipeline: `add_td_to_list`, `prepare_td_for_non_sg`, `prepare_td_for_sg`, `_hardware_enqueue`, `_hardware_dequeue`, `reprime_dtd`.
- SG/bounce handling for short-packet-limited hardware: `sglist_get_invalid_entry`, `sglist_do_bounce`, `sglist_do_debounce`.
- Endpoint/gadget ops tables: `usb_ep_ops`, `usb_gadget_ops`.
- IRQ/control path: `isr_reset_handler`, `isr_setup_packet_handler`, `isr_tr_complete_handler`, `udc_irq`.
- Startup/teardown: `init_eps`, `destroy_eps`, `ci_udc_start/stop`, `udc_start`, `ci_hdrc_gadget_init/destroy`.

Dependencies/integration:
- Depends heavily on ChipIdea core register accessors/macros from `ci.h`, `bits.h`, OTG helpers, and Linux gadget APIs.
- Integrates with runtime PM, USB PHY, OTG FSM, pinctrl, DMA pools, scatterlists, and the gadget UDC core (`usb_add_gadget_udc`, `usb_udc_vbus_handler`).
- `ci_hdrc_gadget_init()` installs a role driver (`ci_role_driver`) used by the broader ChipIdea dual-role framework.

Risks:
- Very concurrency-sensitive: many lock drop/reacquire sections around callbacks and gadget driver hooks.
- Hardware revision quirks are embedded (`CI_REVISION_22`, `24`, short packet limits), so behavior is revision-dependent.
- DMA/TD lifetime is subtle: pending TD freeing is intentionally delayed one descriptor to avoid hardware use-after-free.
- SG support has strict alignment/bounce assumptions; unsupported SG patterns fail early.
- Control endpoint path nukes previous EP0 traffic aggressively; unexpected setup/data overlap could be hard to debug.

Study notes:
- Read as three layers: low-level register ops, TD queue construction, then gadget/ISR glue.
- EP0 logic is special: direction flips, status-phase queuing, and standard-request short-circuiting happen here instead of in gadget drivers.
- Power-management hooks (`udc_suspend/resume`) use `OP_ENDPTLISTADDR` as a power-loss sentinel.

## `sources/bpf-next/drivers/usb/chipidea/udc.h`
Purpose: ABI/layout header for ChipIdea gadget transfer structures and request wrappers.

Important symbols/configuration:
- Direction indices: `RX`, `TX`.
- DMA-visible transfer descriptor `struct ci_hw_td` with bitfields like `TD_TERMINATE`, `TD_STATUS_*`, `TD_IOC`, `TD_TOTAL_BYTES`, `TD_MULTO`.
- DMA-visible queue head `struct ci_hw_qh` with `QH_IOS`, `QH_MAX_PKT`, `QH_ZLT`, `QH_MULT`.
- Software tracking nodes: `struct td_node`, `struct ci_hw_req`.
- Public entry points gated by `CONFIG_USB_CHIPIDEA_UDC`: `ci_hdrc_gadget_init`, `ci_hdrc_gadget_destroy`.

Dependencies/integration:
- Consumed by `udc.c`; layout must match controller hardware expectations.
- Uses packed/aligned structures, little-endian fields, Linux `usb_request`, `sg_table`, and list primitives.

Risks:
- Hardware ABI sensitive: any field/layout change breaks DMA descriptor interpretation.
- `TD_ADDR_MASK` and page-array semantics are controller-specific; masking/alignment mistakes would corrupt transfers.

Study notes:
- This file is the descriptor contract between software and the ChipIdea DMA engine.
- `ci_hw_req` embeds `usb_request`, so gadget-layer requests are extended in place rather than wrapped by pointers.

## `sources/bpf-next/drivers/usb/chipidea/ulpi.c`
Purpose: ULPI viewport access support for ChipIdea controllers using an external ULPI PHY.

Important symbols/configuration:
- Viewport bit macros: `ULPI_WAKEUP`, `ULPI_RUN`, `ULPI_WRITE`, `ULPI_SYNC_STATE`, `ULPI_ADDR`, `ULPI_DATA`.
- Access helpers: `ci_ulpi_wait`, `ci_ulpi_read`, `ci_ulpi_write`.
- Lifecycle: `ci_ulpi_init`, `ci_ulpi_exit`, `ci_ulpi_resume`.

Dependencies/integration:
- Depends on ChipIdea register helpers (`hw_read`, `hw_write`, `hw_phymode_configure`) and the kernel ULPI framework (`ulpi_register_interface`).
- Only activates when `ci->platdata->phy_mode == USBPHY_INTERFACE_MODE_ULPI`.

Risks:
- Polling loops are fixed-time busy waits; failures surface as `-ETIMEDOUT`.
- `ci_ulpi_resume()` assumes ULPI sync becomes visible within 100 ms.

Study notes:
- This file is narrow in scope: it exposes a register-backed ULPI bus shim so higher layers can identify/configure the PHY.
- `hw_phymode_configure()` before interface registration is important; otherwise viewport accesses may not work.

## `sources/bpf-next/drivers/usb/chipidea/usbmisc_imx.c`
Purpose: SoC-specific non-core USB register programming for i.MX/VF/S32 families: over-current polarity, wakeup sources, HSIC, ULPI mode, charger detection, power-loss recovery, and pullup/VBUS comparator quirks.

Important symbols/configuration:
- `struct usbmisc_ops` is the core dispatch table; per-SoC instances (`imx25_usbmisc_ops`, `imx6q_usbmisc_ops`, `imx7d_usbmisc_ops`, `imx95_usbmisc_ops`, etc.) define behavior.
- Public exported wrappers: `imx_usbmisc_init`, `imx_usbmisc_init_post`, `imx_usbmisc_hsic_set_connect`, `imx_usbmisc_charger_detection`, `imx_usbmisc_pullup`, `imx_usbmisc_suspend`, `imx_usbmisc_resume`.
- DT match table `usbmisc_imx_dt_ids` selects ops by compatible string.
- Charger-detection flow for i.MX7D is fully implemented here (`imx7d_charger_detection` plus primary/secondary/DCD helpers).

Dependencies/integration:
- Depends on `ci_hdrc_imx.h` for `struct imx_usbmisc_data`.
- Integrates with platform device probing, OF matching, PHY charger state fields, and ChipIdea/i.MX suspend-resume flows.
- Multiple functions expect board data flags like `disable_oc`, `oc_pol_configured`, `hsic`, `ulpi`, `ext_id`, `ext_vbus`, `available_role`.

Risks:
- Large matrix of SoC-specific register offsets and semantics; easy place for regressions when adding new compatibles.
- Several “power lost” checks rely on magic reset values (`0x30001000`) or unconditional `1` for S32G.
- Charger detection uses timed sleeps and direct PHY register sequencing; racey if other code touches the same registers.

Study notes:
- Best mental model: thin policy wrappers around register programming, selected by `compatible`.
- The exported API is what the rest of the i.MX ChipIdea glue likely consumes; this file does not own the controller, only its sideband registers.
- The 2025 NXP copyright line suggests active maintenance in newer SoC support areas.

## `sources/bpf-next/drivers/usb/class/Kconfig`
Purpose: Kconfig menu for USB class drivers in this directory.

Important symbols/configuration:
- `USB_ACM`: CDC ACM modem/serial.
- `USB_PRINTER`: USB printer class.
- `USB_WDM`: CDC WMC device-management channel.
- `USB_TMC`: USB Test and Measurement Class.

Dependencies/integration:
- `USB_ACM` depends on `TTY`; others are unconditional tristates here.
- These options map directly to objects in the adjacent `Makefile`.

Risks:
- Minimal; main effect is build inclusion and module naming.

Study notes:
- Useful for mapping source files to config toggles and module names: `cdc-acm`, `usblp`, `cdc-wdm`, `usbtmc`.

## `sources/bpf-next/drivers/usb/class/Makefile`
Purpose: build wiring for USB class driver objects.

Important symbols/configuration:
- `obj-$(CONFIG_USB_ACM) += cdc-acm.o`
- `obj-$(CONFIG_USB_PRINTER) += usblp.o`
- `obj-$(CONFIG_USB_WDM) += cdc-wdm.o`
- `obj-$(CONFIG_USB_TMC) += usbtmc.o`

Dependencies/integration:
- Directly ties Kconfig symbols to object compilation.

Risks:
- None beyond standard config/build linkage.

Study notes:
- Confirms that `cdc-acm.c`, `cdc-wdm.c`, and `usblp.c` are standalone module entry points in this subset.

## `sources/bpf-next/drivers/usb/class/cdc-acm.c`
Purpose: USB CDC ACM serial/modem driver bridging USB ACM interfaces to the Linux TTY layer as `ttyACM*`.

Important symbols/configuration:
- Minor management: `acm_minors`, `acm_get_by_minor`, `acm_alloc_minor`, `acm_release_minor`.
- Control requests: `acm_ctrl_msg`, `acm_set_control`, `acm_set_line`, `acm_send_break`.
- URB lifecycle: `acm_ctrl_irq`, `acm_read_bulk_callback`, `acm_write_bulk`, `acm_submit_read_urb(s)`, `acm_poison_urbs`.
- TTY integration: `acm_port_ops`, `acm_ops`, `acm_tty_*`, `acm_port_activate/shutdown`.
- Probe/disconnect/PM: `acm_probe`, `acm_disconnect`, `acm_suspend/resume/reset_resume`.
- Quirk/device matching table `acm_ids` is extensive and operationally important.
- New quirk bits are defined inside `acm_ctrl_msg`: `VENDOR_CLASS_DATA_IFACE`, `ALWAYS_POLL_CTRL`.

Dependencies/integration:
- Depends on `cdc-acm.h`, USB CDC descriptors, TTY core, PM/autosuspend, sysfs attributes, and USB class driver registration.
- Claims both control and data interfaces when they are separate.
- Exposes sysfs attributes for ACM capabilities and country-code descriptors when present.

Risks:
- Complex probe logic for malformed descriptors, combined interfaces, vendor-class data interfaces, and device-specific quirks.
- Notification reassembly (`notification_buffer`, `nb_index`) handles fragmented interrupt data; buffer growth and state resets matter.
- Resume/suspend path coordinates delayed writes, ctrl polling, and read URBs; ordering bugs can wedge the device.
- Quirk flags materially change semantics, especially `ALWAYS_POLL_CTRL` and interface-matching assumptions.

Study notes:
- The core architecture is: USB control/data URBs + `tty_port` wrapper + large quirk table.
- Write path is bounded by `ACM_NW` preallocated write buffers; reads use multiple URBs and throttle/unthrottle semantics.
- This file recently carries a targeted Lenovo/INGENIC quirk with persistent control polling, indicating active accommodation of odd composite devices.

## `sources/bpf-next/drivers/usb/class/cdc-acm.h`
Purpose: private header for the CDC ACM driver’s state, limits, and quirk definitions.

Important symbols/configuration:
- Device numbering: `ACM_TTY_MAJOR`, `ACM_TTY_MINORS`, `ACM_MINOR_INVALID`.
- Buffer counts: `ACM_NW`, `ACM_NR`.
- Core structs: `acm_wb`, `acm_rb`, `acm`.
- Bit indices in `acm.flags`: `EVENT_TTY_WAKEUP`, `EVENT_RX_STALL`, `ACM_THROTTLED`, `ACM_ERROR_DELAY`.
- Quirk flags: `NO_UNION_NORMAL`, `SINGLE_RX_URB`, `NO_CAP_LINE`, `IGNORE_DEVICE`, `QUIRK_CONTROL_LINE_STATE`, `CLEAR_HALT_CONDITIONS`, `SEND_ZERO_PACKET`, `DISABLE_ECHO`, `MISSING_CAP_BRK`, `NO_UNION_12`.

Dependencies/integration:
- Consumed only by `cdc-acm.c`.
- Embeds USB, tty, PM, line-coding, waitqueue, and workqueue state in one driver object.

Risks:
- The quirk bit namespace is central to probe/runtime behavior; adding bits requires careful coordination with `acm_ids`.
- `read_urbs[ACM_NR]` is fixed-size while runtime use is bounded by `rx_buflimit`.

Study notes:
- This header is the behavioral map for `cdc-acm.c`; reading it first makes the large `.c` file easier to navigate.

## `sources/bpf-next/drivers/usb/class/cdc-wdm.c`
Purpose: USB CDC WDM driver exposing device-management/control channels as `cdc-wdm*` chardevs, with optional WWAN-core integration.

Important symbols/configuration:
- State bits: `WDM_IN_USE`, `WDM_DISCONNECTING`, `WDM_READ`, `WDM_RESPONDING`, `WDM_SUSPENDING`, `WDM_RESETTING`, `WDM_OVERFLOW`, `WDM_WWAN_IN_USE`, etc.
- Core object: `struct wdm_device`.
- I/O callbacks: `wdm_out_callback`, `wdm_in_callback`, `wdm_int_callback`.
- File ops: `wdm_read`, `wdm_write`, `wdm_poll`, `wdm_fsync`, `wdm_flush`, `wdm_ioctl`, `wdm_open/release`.
- URB/work helpers: `service_outstanding_interrupt`, `wdm_rxwork`, `service_interrupt_work`, `poison_urbs`.
- Integration APIs: `usb_cdc_wdm_register()` exports WDM as a subdriver for other USB drivers.
- Optional WWAN bridge under `CONFIG_WWAN`: `wdm_wwan_port_*`, `wdm_wwan_init/deinit/rx`.

Dependencies/integration:
- Uses CDC control requests (`SEND_ENCAPSULATED_COMMAND`, `GET_ENCAPSULATED_RESPONSE`), a class chardev, and optionally the WWAN framework.
- `wdm_probe()` binds directly to DMM subclass interfaces; `usb_cdc_wdm_register()` allows reuse without owning the interface.

Risks:
- Heavily state-machine driven with concurrent URB callbacks, workqueues, file ops, reset/suspend, and optional WWAN ownership.
- Response assembly handles overflow by flagging `WDM_OVERFLOW`; partial data and error timing can affect userspace semantics.
- Shared legacy chardev vs WWAN mode is mutually exclusive and enforced via `WDM_WWAN_IN_USE`.

Study notes:
- Unlike `cdc-acm`, this is a control-channel driver, not a tty driver.
- The key pattern is interrupt notification triggering a control read URB; actual payloads arrive via EP0 control transfers, not bulk endpoints.
- `usb_cdc_wdm_register()` is important ABI surface for composite modem drivers.

## `sources/bpf-next/drivers/usb/class/usblp.c`
Purpose: USB printer class driver exposing printer interfaces as `lp*` character devices with protocol selection, reads/writes, status polling, and IEEE 1284 device ID access.

Important symbols/configuration:
- Core object: `struct usblp`.
- Protocol/ioctl support: `LPIOC_GET_DEVICE_ID`, `LPIOC_GET_PROTOCOLS`, `LPIOC_SET_PROTOCOL`, `LPIOC_HP_SET_CHANNEL`, `LPIOC_SOFT_RESET`, old `LPGETSTATUS`/`LPABORT`.
- Protocol discovery/selection: `usblp_select_alts`, `usblp_set_protocol`.
- Data path: `usblp_submit_read`, `usblp_bulk_read`, `usblp_bulk_write`, `usblp_read`, `usblp_write`.
- Control path: `usblp_ctrl_msg`, `usblp_read_status`, `usblp_get_id`, `usblp_reset`, `usblp_hp_channel_change_request`.
- Quirk handling: `quirk_printers`, `USBLP_QUIRK_BIDIR`, `USBLP_QUIRK_USB_INIT`, `USBLP_QUIRK_BAD_CLASS`.
- Module parameter: `proto_bias` influences default protocol choice.

Dependencies/integration:
- Integrates with USB printer class descriptors, class chardev registration, sysfs attribute `ieee1284_id`, and autosuspend.
- Uses alternate interface settings to switch among printer protocols 1/1, 1/2, 1/3.

Risks:
- Open/close and disconnect handling is old-style and mutex-heavy; URB cleanup relies on anchored URBs and `present/used` flags.
- Bidirectional behavior is intentionally disabled for known broken printers; protocol selection materially changes endpoint topology.
- Userspace-visible semantics depend on blocking waits and partial-write handling; `O_NONBLOCK` requires poll/select-aware callers.

Study notes:
- The driver treats printer protocols as alternate settings, not separate interfaces.
- `proto_bias` and ioctl-based protocol switching are central if a device supports multiple printer transports.
- Device ID caching includes raw IEEE 1284 length bytes in the internal buffer; sysfs strips them by printing from `+2`.
