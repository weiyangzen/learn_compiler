## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_glink.c`
- Purpose: Qualcomm PMIC GLINK-backed UCSI transport driver. It bridges the generic UCSI core to a PMIC GLINK mailbox, plus optional per-port orientation GPIOs.
- Important symbols: `struct pmic_glink_ucsi` holds GLINK client state, completions, registration work, and `read_buf`; `pmic_glink_ucsi_read()` and `pmic_glink_ucsi_locked_write()` implement request/response transport; `pmic_glink_ucsi_ops` binds this into `ucsi_create()`.
- Dependencies: Qualcomm PMIC GLINK (`pmic_glink_send`, `devm_pmic_glink_client_alloc`), Qualcomm PDR service state notifications, generic UCSI core, Type-C mux/orientation APIs, firmware child nodes for `"reg"` and optional `"orientation"` GPIOs.
- Integration role: probe allocates the UCSI object, loads SoC quirks from `of_match_device()`, discovers connector GPIOs, registers a GLINK client, and defers `ucsi_register()`/`ucsi_unregister()` based on PD service up/down events via `register_work`.
- Risks: response parsing is version-sensitive and partially heuristic before registration; `pmic_glink_ucsi_read_ack()` silently drops nonzero `ret_code`; registration state uses both `state_lock` and unlocked `ucsi_registered`; `remove()` only unregisters UCSI and relies on managed cleanup ordering for destroy/unregister correctness.
- Study notes: notable quirks are `UCSI_NO_PARTNER_PDOS`, `UCSI_DELAY_DEVICE_PDOS`, and `UCSI_USB4_IMPLIES_USB`; notification path reads fresh CCI on `UC_UCSI_USBC_NOTIFY_IND` instead of trusting the indication payload.

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_huawei_gaokun.c`
- Purpose: Huawei MateBook E Go EC-backed UCSI driver with extra EC-side USB/DP altmode handling and DP HPD bridge integration.
- Important symbols: `struct gaokun_ucsi` owns EC/UCSI/notifier/delayed registration state; `struct gaokun_ucsi_port` tracks per-port orientation, mux, DP pin assignment, HPD state, and optional DRM bridge; `gaokun_ucsi_notify()` multiplexes EC USB and UCSI events.
- Dependencies: Huawei EC platform API (`gaokun_ec_ucsi_*`), generic UCSI core, DP altmode constants, DRM DP HPD auxiliary bridges, child firmware nodes with `"reg"`.
- Integration role: normal UCSI read/write paths come from EC fixed-size buffers, while altmode state is refreshed from a sideband EC register (`gaokun_ucsi_reg`) and reflected through bridge HPD notifications plus orientation updates.
- Risks: `GET_IDX(updt)` uses `ffs()-1`, so zero `port_updt` yields `-1` and is handled indirectly; there is deliberate timeout-based fallback when USB events never arrive; notifier registration is delayed 3 seconds because early EC behavior is unreliable.
- Study notes: mode normalization rewrites Huawei-specific DP pin enums to generic `DP_PIN_ASSIGN_*` / `TYPEC_STATE_*`; `gaokun_ucsi_complete_usb_ack()` completes all ports after one USB event, matching the comment that USB notification unblocks all pending altmode enables.

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_stm32g0.c`
- Purpose: I2C UCSI driver for STM32G0 Type-C/PD controllers, with optional asynchronous firmware update and STM32 bootloader support.
- Important symbols: `struct ucsi_stm32g0` tracks runtime I2C client, optional bootloader client at fixed address `0x51`, bootloader mode, firmware name, suspend state, and UCSI handle; `ucsi_stm32g0_bl_*()` implements STM32 AN4221 bootloader protocol; `ucsi_stm32g0_fw_cb()` performs flash/update flow.
- Dependencies: Linux I2C core, firmware loader (`request_firmware_nowait`), interrupt subsystem, UCSI core, STM32 bootloader protocol details, device property `"firmware-name"`.
- Integration role: probe first creates the UCSI object, detects whether normal firmware or bootloader is responding, optionally registers live UCSI immediately, and if firmware updating is enabled, asynchronously reflashes or updates firmware without stalling boot.
- Risks: firmware flashing tears down and re-registers IRQ/UCSI mid-flight; bootloader detection is speculative and depends on read failures at normal UCSI address; global mass erase and option-byte writes are destructive if mis-targeted; suspend/resume only applies outside bootloader mode.
- Study notes: bootloader transport uses explicit XOR/checksum framing and ACK/NACK/BUSY status bytes; IRQ handler reads CCI directly and sets `wakeup_event` while suspended, then resume synthesizes a PM wakeup after `synchronize_irq()`.

## `sources/bpf-next/drivers/usb/typec/ucsi/ucsi_yoga_c630.c`
- Purpose: Lenovo Yoga C630 EC-backed UCSI driver with vendor quirks for alternate mode reporting and right-port DP/HPD handling.
- Important symbols: `struct yoga_c630_ucsi` stores EC/UCSI/notifier/bridge/version; `yoga_c630_ucsi_sync_control()` fakes or suppresses broken altmode responses; `yoga_c630_ucsi_read_port0_status()` decodes a Lenovo EC mux register and updates orientation/HPD state.
- Dependencies: Lenovo EC platform API, generic UCSI core, DRM DP HPD bridge, Type-C DP definitions, auxiliary bus, child fwnodes with `"reg"`.
- Integration role: the driver provides standard EC-backed UCSI access but patches EC behavior: it fakes DP altmode for connector 1, ignores bogus connector 2 altmodes, and corrects `GET_CURRENT_CAM` off-by-one results.
- Risks: connector numbering assumptions are hardcoded around two ports and DP only on port 0; altmode sanitation deliberately hides EC output, so regressions may be masked; bridge notification is tied to EC USB/HPD events, not pure UCSI connector status.
- Study notes: `update_altmodes()` trims repeated SOP altmodes in-place; only connector 1 is marked orientation-aware.

## `sources/bpf-next/drivers/usb/typec/wusb3801.c`
- Purpose: Type-C port controller driver for the Willsemi WUSB3801 using regmap and the generic Linux Type-C port framework.
- Important symbols: large register/bitfield map for device status/control; `struct wusb3801` stores `typec_capability`, current partner/port state, regmap, and VBUS regulator; `wusb3801_hw_update()` is the main state machine syncing hardware status into Type-C core objects.
- Dependencies: I2C, regmap, regulator framework, Type-C core, firmware child node `"connector"` with standard Type-C properties including `"typec-power-opmode"`.
- Integration role: probe reads firmware-described capabilities, programs the controller (`CTRL0`), registers a Type-C port, snapshots initial status, and then updates roles/orientation/partner state from IRQ-driven status reads.
- Risks: partner transitions drive regulator enable/disable based only on detected partner type; no debounce/state filtering beyond controller behavior; probe requires a `vbus` regulator and connector child node and fails hard if absent.
- Study notes: preferred role is translated into controller TRY bits; sink-side advertised current is only taken from hardware when partner is a source, otherwise the configured local power opmode is used.

## `sources/bpf-next/drivers/usb/usb-skeleton.c`
- Purpose: example USB character driver showing bulk IN/OUT I/O, autosuspend hooks, URB lifetime, disconnect safety, and reset handling.
- Important symbols: `struct usb_skel` caches endpoints, read buffer/URB, inflight write limiting, error state, kref, and disconnect synchronization; `skel_read()` and `skel_write()` are the core file operations; `skel_draw_down()` cancels pending I/O for flush/suspend/reset.
- Dependencies: USB core, character-device style `usb_class_driver`, user copy helpers, semaphores/mutexes/spinlocks, autosuspend helpers.
- Integration role: probe finds one bulk-in and one bulk-out endpoint, allocates persistent read resources, registers a minor node, and file ops expose simple buffered reads and asynchronous writes via anchored URBs.
- Risks: this is intentionally minimal and not protocol-aware; read path shares one persistent URB/buffer and allows only one concurrent reader; write completion records only the last error; disconnect ordering depends on `io_mutex` and URB killing to keep use-after-free away.
- Study notes: `MAX_TRANSFER` stays below `PAGE_SIZE`; `WRITES_IN_FLIGHT` caps memory pressure; reset paths use `pre_reset`/`post_reset` so later opens see `-EPIPE`.

## `sources/bpf-next/drivers/usb/usbip/Kconfig`
- Purpose: build-time configuration for USB/IP core, virtual host controller, host exporter, and virtual device controller.
- Important symbols/configuration: `USBIP_CORE` selects `USB_COMMON` and `SGL_ALLOC`; `USBIP_VHCI_HC_PORTS` and `USBIP_VHCI_NR_HCS` size the virtual host topology; `USBIP_DEBUG` gates `DEBUG` compile-time logging.
- Dependencies: network stack for all USB/IP, `USB` for VHCI/host, `USB_GADGET` for VUDC.
- Integration role: these symbols control which objects the Makefile emits and define constants consumed in headers such as `vhci.h`.
- Risks: port/controller sizing materially changes memory footprint and sysfs surface; `USBIP_DEBUG` changes logging volume globally.
- Study notes: VHCI port count is per virtual controller, then doubled at runtime because each controller exposes separate USB2 and USB3 root hubs.

## `sources/bpf-next/drivers/usb/usbip/Makefile`
- Purpose: object composition for USB/IP subsystems.
- Important symbols/configuration: `ccflags-$(CONFIG_USBIP_DEBUG) := -DDEBUG`; `usbip-core-y`, `vhci-hcd-y`, `usbip-host-y`, and `usbip-vudc-y` define per-module object lists.
- Dependencies: directly mirrors `Kconfig` symbols.
- Integration role: maps the codebase split into core transport/event code, client-side VHCI, server-side host stub, and virtual gadget controller.
- Risks: debug builds alter `pr_fmt` behavior in `usbip_common.h`; link order matters for per-module init/exit composition.
- Study notes: host exporter module is `usbip-host`, client is `vhci-hcd`, gadget side is `usbip-vudc`.

## `sources/bpf-next/drivers/usb/usbip/stub.h`
- Purpose: shared data structures and interfaces for the USB/IP host-side exporter (“stub”) implementation.
- Important symbols: `struct stub_device` wraps a physical `usb_device`, common `usbip_device`, URB bookkeeping lists, unlink queues, and tx waitqueue; `struct stub_priv` stores one remote submit request’s state, including split-SG support; `struct bus_id_priv` tracks sysfs-exportable bus IDs.
- Dependencies: USB core, list/spinlock/waitqueue infrastructure, `usbip_common.h`.
- Integration role: defines the contract among `stub_dev.c`, `stub_main.c`, `stub_rx.c`, and `stub_tx.c`.
- Risks: comments make clear that `stub_priv` must always live on exactly one list under `priv_lock`; violating that invariant would corrupt cleanup and tx paths.
- Study notes: bus ID statuses (`OTHER`, `REMOV`, `ADDED`, `ALLOC`) drive whether `stub_probe()` claims a device and whether userspace-visible matching state survives disconnect/rebind.

## `sources/bpf-next/drivers/usb/usbip/stub_dev.c`
- Purpose: USB device driver that binds to exportable physical USB devices and manages sysfs control for starting/stopping TCP-backed USB/IP sessions.
- Important symbols: sysfs attrs `usbip_status` and `usbip_sockfd`; `stub_shutdown_connection()`, `stub_device_reset()`, and `stub_device_unusable()` implement common event-handler callbacks; `stub_probe()` claims eligible devices by bus ID.
- Dependencies: generic USB device-driver registration, kernel sockets, kernel threads for `stub_rx_loop`/`stub_tx_loop`, busid table helpers from `stub_main.c`, event handling from `usbip_common`.
- Integration role: once a userspace daemon writes a connected socket FD, it creates per-device RX/TX threads, flips `ud.status` to `SDEV_ST_USED`, and thereafter acts as the server-side endpoint for exported URBs.
- Risks: sysfs socket handoff relies on raw file descriptors and synchronous state transitions; disconnect path must coordinate hub-port release, event-handler shutdown, and `stub_device_free()` without racing RX/TX threads.
- Study notes: devices on `vhci_hcd` and USB hubs are explicitly rejected; claiming is done through `usb_hub_claim_port()` so the physical device stops binding to normal function drivers while exported.

## `sources/bpf-next/drivers/usb/usbip/stub_main.c`
- Purpose: module entry/exit and bus-ID table management for the USB/IP host exporter.
- Important symbols: fixed-size `busid_table[MAX_BUSID]`, `get_busid_priv()`/`put_busid_priv()`, `add_match_busid()`/`del_match_busid()`, driver attrs `match_busid` and `rebind`, `stub_priv_cache`.
- Dependencies: USB device driver registration, slab cache API, shared stub structures.
- Integration role: controls which physical devices are eligible for export via sysfs driver attributes and owns the slab cache used for per-URB `stub_priv`.
- Risks: bus ID table is capacity-limited to 16 entries; locking is two-tiered (`busid_table_lock` plus per-entry lock), so callers must follow the documented ownership rules; rebind path depends on device core attach behavior and parent locking.
- Study notes: module exit deregisters the stub driver, then explicitly rebinds previously exported devices back to normal drivers via `stub_device_rebind()`.

## `sources/bpf-next/drivers/usb/usbip/stub_rx.c`
- Purpose: server-side receive path for USB/IP submit/unlink PDUs, translating network requests into local URBs on physical USB devices.
- Important symbols: request classifiers/tweakers (`is_clear_halt_cmd`, `tweak_set_interface_cmd`, etc.), `stub_recv_cmd_submit()`, `stub_recv_cmd_unlink()`, `get_pipe()`, `masking_bogus_flags()`.
- Dependencies: USB core/HCD APIs, scatter-gather helpers, `usbip_common` transport helpers, stub list management.
- Integration role: RX thread parses PDUs, validates target device and endpoint, reconstructs URBs from wire format, receives payload/iso descriptors, optionally rewrites special control requests, and submits URBs to the physical device.
- Risks: SG fallback is complex: if the host HCD lacks SG support, one wire request becomes multiple URBs that later must be reassembled; malformed flags/endpoints/iso counts trigger event-driven teardown; some tweak paths directly execute operations instead of submitting the original URB.
- Study notes: special control requests are intercepted because raw forwarded control URBs are insufficient for `CLEAR_FEATURE(HALT)`, `SET_INTERFACE`, `SET_CONFIGURATION`, and port reset semantics.

## `sources/bpf-next/drivers/usb/usbip/stub_tx.c`
- Purpose: server-side transmit/completion path, converting completed local URBs and unlink completions back into USB/IP reply PDUs.
- Important symbols: `stub_complete()` completion handler, `stub_send_ret_submit()`, `stub_send_ret_unlink()`, `stub_enqueue_ret_unlink()`.
- Dependencies: kernel socket sendmsg, scatter-gather helpers, `usbip_alloc_iso_desc_pdu()`, stub list queues.
- Integration role: completed URBs move from `priv_init` to `priv_tx`; TX thread serializes headers, payload, and iso descriptors, sends them over TCP, then frees URB-private state.
- Risks: split-SG reassembly and isochronous packing are sensitive to length/accounting correctness; completion path deliberately ignores closed connections until cleanup; malloc/send failures escalate to USB/IP event-handler shutdown.
- Study notes: unlink replies are logically separate PDUs and are sent after submit replies, matching the race-handling comment in `stub_tx_loop()`.

## `sources/bpf-next/drivers/usb/usbip/usbip_common.c`
- Purpose: shared USB/IP core helpers for debugging, PDU packing/endian conversion, TCP receive, URB flag mapping, and iso/xbuf transfer handling.
- Important symbols: `usbip_debug_flag` and sysfs attr; `usbip_pack_pdu()`, `usbip_header_correct_endian()`, `usbip_recv()`, `usbip_recv_iso()`, `usbip_pad_iso()`, `usbip_recv_xbuff()`.
- Dependencies: sockets, USB URB structures, `uapi/linux/usbip.h`, event handler hooks.
- Integration role: this is the protocol/transport layer used by stub, VHCI, and VUDC codepaths.
- Risks: many wire-facing hardening checks live here; notable visible fixes clamp `number_of_packets` on replies and validate iso descriptor lengths/offsets before unpacking or padding to avoid OOB access on malicious packets.
- Study notes: USB/IP maintains its own stable `USBIP_URB_*` flag namespace and maps to kernel `URB_*` flags in both directions, insulating the wire protocol from kernel-internal flag changes.

## `sources/bpf-next/drivers/usb/usbip/usbip_common.h`
- Purpose: shared protocol definitions, debug macros, event bits, and common structure declarations for all USB/IP roles.
- Important symbols: packet headers (`usbip_header_*`), `USBIP_CMD_*` / `RET_*`, `USBIP_MAX_ISO_PACKETS`, `struct usbip_device`, event masks for stub/VHCI/VUDC, debug flag bits/macros, KCOV helpers.
- Dependencies: USB core, networking, `uapi/linux/usbip.h`, optional KCOV.
- Integration role: central ABI-like header for in-kernel USB/IP modules; many constants directly shape wire parsing and sysfs-visible state.
- Risks: `struct usbip_device` is shared by three roles and couples socket, thread, event, and sysfs-lock state, so misuse can cross-impact shutdown/reset logic; event masks are role-specific despite sharing low-level bits.
- Study notes: `kthread_get_run()` helper packages thread creation plus `get_task_struct()`/wake-up; KCOV hooks allow remote coverage tracking around RX loops.

## `sources/bpf-next/drivers/usb/usbip/usbip_event.c`
- Purpose: central single-threaded event handler for USB/IP device shutdown/reset/unusable transitions.
- Important symbols: global `event_list`, per-device `ud->event` bitmask, `usbip_event_add()`, `usbip_start_eh()`, `usbip_stop_eh()`, and `event_handler()` workqueue callback.
- Dependencies: workqueue API, list/spinlock primitives, `usbip_common.h`.
- Integration role: all roles enqueue device events here instead of performing teardown/reset inline from IRQ/socket contexts.
- Risks: one global single-threaded workqueue serializes all USB/IP event handling, which simplifies races but can delay unrelated devices; duplicate suppression is per-device by scanning `event_list`.
- Study notes: `worker_context` lets code detect “am I running inside the event handler?” via `usbip_in_eh()`; `USBIP_EH_BYE` is treated specially so stop waits only for the remaining bits to drain.

## `sources/bpf-next/drivers/usb/usbip/vhci.h`
- Purpose: shared structures and sizing constants for the USB/IP virtual host controller (client side).
- Important symbols: `struct vhci_device` for one remote attachment, `struct vhci_priv` and `struct vhci_unlink` for pending URBs/unlinks, `struct vhci_hcd` for one USB2 or USB3 virtual root hub, `VHCI_HC_PORTS`, `VHCI_PORTS`, `VHCI_NR_HCS`.
- Dependencies: USB HCD APIs, `usbip_common.h`.
- Integration role: defines the client-side object graph used across `vhci_hcd.c`, `vhci_rx.c`, `vhci_tx.c`, and sysfs code.
- Risks: port indexing is subtle: each controller has two hubs and `rhport` is 0-based inside a given hub, while user-facing port numbers span both hubs and all controllers.
- Study notes: `vdev_to_vhci_hcd()` depends on `vdev->rhport` pointer arithmetic, so `rhport` must be initialized before such conversions are used.

## `sources/bpf-next/drivers/usb/usbip/vhci_hcd.c`
- Purpose: USB HCD implementation that exposes remote USB/IP devices as local virtual USB2/USB3 root-hub ports.
- Important symbols: root-hub emulation (`vhci_hub_status`, `vhci_hub_control`, `rh_port_connect`, `rh_port_disconnect`), URB paths (`vhci_urb_enqueue`, `vhci_urb_dequeue`), event callbacks (`vhci_shutdown_connection`, `vhci_device_reset`), module init that creates platform devices/HCDs.
- Dependencies: USB HCD framework, platform bus, USB/IP core, sysfs support from `vhci_sysfs.c`.
- Integration role: this is the client-side USB controller seen by the rest of the kernel. Userspace attaches a socket/devid/speed via sysfs, VHCI marks a root-hub port connected, and URBs are shipped to the remote exporter.
- Risks: root-hub emulation is intentionally synthetic and incomplete; devnum-0 enumeration has special-case local completion logic; teardown relies on USB core disabling endpoints after synthetic disconnect; suspend support is minimal and mostly blocks when attachments exist.
- Study notes: two HCDs are created per controller: primary USB2 and shared USB3; only controller 0 primary HCD publishes the sysfs management interface.

## `sources/bpf-next/drivers/usb/usbip/vhci_rx.c`
- Purpose: client-side receive path for USB/IP replies from the remote exporter.
- Important symbols: `pickup_urb_and_free_priv()` removes an in-flight URB by seqnum; `vhci_recv_ret_submit()` unpacks payload/iso data and gives URBs back to USB core; `vhci_recv_ret_unlink()` completes local unlink requests.
- Dependencies: `usbip_common` unpack/receive helpers, VHCI pending-queue structures.
- Integration role: RX thread is the point where remote completion becomes local URB completion on the virtual HCD.
- Risks: missing seqnums are treated as protocol errors and tear down the connection; unlink races are expected and logged rather than fatal; received data paths must clear `URB_DMA_MAP_SG` after SG payload reconstruction.
- Study notes: `vhci_priv_tx_empty()` suppresses timeout escalation on idle connections by allowing `-EAGAIN` receives when no URBs are pending.

## `sources/bpf-next/drivers/usb/usbip/vhci_sysfs.c`
- Purpose: sysfs control plane for listing VHCI ports and attaching/detaching remote devices.
- Important symbols: dynamic `status`/`status.N` attrs, `nports`, `attach`, `detach`, helper `valid_port()` hardened with `array_index_nospec()`.
- Dependencies: platform devices/HCD lookup, socket FD lookup, kernel threads, `usbip_common` debug attr, VHCI global arrays.
- Integration role: userspace writes `port sockfd devid speed` to `attach` to create a remote attachment, and writes a port number to `detach` to request shutdown.
- Risks: raw socket FDs are accepted from userspace and must already represent connected `SOCK_STREAM`s; port validation spans multiple controllers and both USB2/USB3 hub halves; status output is formatted text, not a structured ABI.
- Study notes: security hardening comment explains why status exposes `sockfd` rather than kernel socket addresses; attach chooses USB2 vs USB3 hub by `speed >= USB_SPEED_SUPER`.

## `sources/bpf-next/drivers/usb/usbip/vhci_tx.c`
- Purpose: client-side transmit path that serializes local URBs and unlink requests into USB/IP PDUs for the remote exporter.
- Important symbols: `setup_cmd_submit_pdu()`, `vhci_send_cmd_submit()`, `vhci_send_cmd_unlink()`, dequeuers moving entries from tx queues into rx-waiting queues.
- Dependencies: socket sendmsg, scatter-gather helpers, iso descriptor packing from `usbip_common`.
- Integration role: TX thread consumes URBs staged by `vhci_urb_enqueue()` and emits protocol messages over the attached TCP socket.
- Risks: SG handling is asymmetric and relies on setting `URB_DMA_MAP_SG` before packing; send failures immediately escalate to connection error events; unlink requests move to `unlink_rx` and await a later reply.
- Study notes: only OUT payloads carry transfer data on submit; IN URBs send headers plus optional iso descriptors.

## `sources/bpf-next/drivers/usb/usbip/vudc.h`
- Purpose: shared structures for the USB/IP virtual USB device controller, which lets the host machine emulate a USB gadget over USB/IP.
- Important symbols: endpoint/request wrappers (`struct vep`, `struct vrequest`), queued URB wrapper `struct urbp`, tx queue item `struct tx_item`, `struct vudc` containing gadget state, endpoint array, timers, URB queue, tx queue, and shared `usbip_device`.
- Dependencies: USB gadget framework, platform devices, timers, `usbip_common.h`.
- Integration role: header binds together VUDC device, RX/TX, transfer scheduling, and sysfs code.
- Risks: endpoint capabilities and queue state are emulated in software; protocol, timer, and gadget-driver callbacks all share `struct vudc`, so lock discipline matters.
- Study notes: `VIRTUAL_ENDPOINTS` is fixed at ep0 + 15 IN + 15 OUT; transfer scheduling has an explicit `transfer_timer` abstraction with `RUNNING/IDLE/STOPPED` states.

## `sources/bpf-next/drivers/usb/usbip/vudc_dev.c`
- Purpose: core VUDC device implementation: gadget/endpoint ops, event-handler callbacks, URB wrapper allocation, and platform probe/remove.
- Important symbols: `alloc_urbp()` / `free_urbp_and_urb()`, endpoint search `vudc_find_endpoint()`, gadget ops (`vgadget_pullup`, `vgadget_udc_start`, `vgadget_udc_stop`), endpoint ops (`vep_queue`, `vep_dequeue`, halt/wedge), event callbacks (`vudc_shutdown`, `vudc_device_reset`), and `vudc_probe()`.
- Dependencies: USB gadget core, platform bus, USB/IP common event model, transfer timer init.
- Integration role: exposes a software UDC to gadget drivers, and uses USB/IP transport/event machinery to connect that emulated gadget to remote VHCI clients.
- Risks: `pullup` is the switch that starts/stops event handling and descriptor caching, so gadget-driver sequencing matters; shutdown/reset paths must stop activity and optionally invoke gadget disconnect/reset callbacks outside locks; endpoint queueing is simple FIFO without hardware backpressure.
- Study notes: `init_vudc_hw()` synthesizes endpoint names/capabilities and marks all non-ep0 endpoints as bulk/int/iso capable; `dev_pm_syscore_device` is not involved here, unlike VHCI’s client-side virtual devices.
