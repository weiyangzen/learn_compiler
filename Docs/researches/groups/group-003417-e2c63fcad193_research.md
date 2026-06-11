## `sources/bpf-next/drivers/usb/gadget/function/f_obex.c`
- Purpose: implements a USB CDC OBEX gadget function as a thin `gserial` byte-stream passthrough; protocol handling is intentionally left to user space.
- Core state is `struct f_obex`, which embeds `struct gserial` plus control/data interface IDs, current altsetting, and allocated serial line number.
- Descriptor model is CDC OBEX-specific: one control interface, one data interface with alt `0` NOP and alt `1` active bulk IN/OUT, plus CDC header/union/OBEX functional descriptors. Only FS/HS descriptors are provided.
- `obex_set_alt()` is the operational switch: control interface only accepts alt `0`; data interface accepts `0/1`, disconnects existing `gserial`, configures endpoints by speed, and connects on alt `1`. `obex_disable()` always disconnects.
- `obex_connect()` / `obex_disconnect()` call `usb_function_activate()` / `usb_function_deactivate()`, and `bind_deactivated = true` means enumeration can be held off until the backing serial service is ready.
- Integration points: depends on `u_serial.h` (`gserial_*`, line allocation, connect/disconnect), configfs uses `struct f_serial_opts`, and `DECLARE_USB_FUNCTION_INIT(obex, ...)` registers the function for gadget composition.
- Risks/study notes: global static descriptors are patched at bind time, so correctness relies on serialized bind/setup paths; `cur_alt` is shared across both interfaces; `can_support_obex()` hard-requires altsetting support; no SuperSpeed support is present.

## `sources/bpf-next/drivers/usb/gadget/function/f_phonet.c`
- Purpose: exposes a USB CDC Phonet function as a Linux `net_device`, translating USB bulk traffic into Phonet sk_buffs and vice versa.
- Main object is `struct f_phonet`: USB function, RX reassembly state (`rx.skb` + lock), backing `net_device`, IN/OUT endpoints, one TX request, and a flexible array of RX requests sized by `phonet_rxq_size` (default `17`).
- USB descriptors define a CDC-like two-interface layout: control interface plus data interface with alt `0` inactive / alt `1` active. Only FS/HS descriptors are present.
- TX path: `pn_net_xmit()` only accepts `ETH_P_PHONET`, uses a single `in_req`, queues it on `in_ep`, and stops the netdev queue until `pn_tx_complete()` updates stats and wakes it again.
- RX path: `pn_rx_submit()` allocates a full page per request; `pn_rx_complete()` reassembles multi-request frames into `fp->rx.skb`, uses page frags, detects last fragment via short packet, and injects finished packets with `netif_rx()`.
- `pn_set_alt()` owns runtime activation: control interface only allows alt `0`; data alt `1` configures/enables endpoints, publishes `port->usb`, marks carrier on, and submits the RX queue. `__pn_reset()` tears all of that down.
- Integration role: couples gadget composite plumbing to Phonet networking via `u_phonet.h`/`u_ether.h`; configfs exposes `ifname`; `gphonet_setup_default()`, `gphonet_register_netdev()`, and `gphonet_cleanup()` provide the netdev lifecycle.
- Risks/study notes: single-request TX and `tx_queue_len = 1` intentionally serialize output; RX fragment handling is subtle and capacity-limited by `MAX_SKB_FRAGS`; binding assumes serialized access to `phonet_opts->bound`; no SuperSpeed descriptors.

## `sources/bpf-next/drivers/usb/gadget/function/f_printer.c`
- Purpose: implements a USB printer gadget function with a userspace-facing character device, so a daemon can service printer-class traffic over ordinary file I/O.
- `struct printer_dev` is the central state holder: endpoints, request free/active/completed lists, waitqueues, current RX cursor, printer status/reset flags, char-device metadata, queue length, PnP string pointer, and embedded `usb_function`.
- USB side is a standard printer-class interface with two bulk endpoints and FS/HS/SS descriptor tables. `printer_func_setup()` handles class requests `GET_DEVICE_ID`, `GET_PORT_STATUS`, and `SOFT_RESET`; `gprinter_req_match()` filters matching ep0 requests early.
- File operations provide the userspace bridge: `printer_read()` drains completed RX requests with partial-buffer carryover; `printer_write()` chunks writes into queued TX requests; `printer_fsync()` waits for `tx_reqs_active` to drain; `printer_poll()` advertises RX/TX readiness; `printer_ioctl()` gets/sets printer status.
- Bind path: `printer_func_bind()` allocates interface/endpoint descriptors, preallocates `q_len` TX and RX requests, creates a class device `g_printerN`, and registers a char device. Configfs instance options expose `pnp_string` and `q_len`.
- Instance management uses an `ida`-allocated minor space (`PRINTER_MINORS = 4`) plus `gprinter_setup()` / `gprinter_cleanup()` for class and chrdev-region lifetime. `gprinter_alloc()` copies instance options into a fresh `printer_dev`.
- Integration role: combines composite USB function logic, configfs configuration, device node creation, and bidirectional request queueing; depends on `u_printer.h`/`linux/usb/g_printer.h`.
- Risks/study notes: `printer_soft_reset()` has a suspicious loop that iterates `rx_reqs_active` but takes entries from `rx_buffers.next`; `printer_open()` always `kref_get()`s even on the `-EBUSY` path; request/list choreography is nontrivial and worth tracing carefully when studying reset/error behavior.

## `sources/bpf-next/drivers/usb/gadget/function/f_rndis.c`
- Purpose: provides an RNDIS Ethernet gadget function, combining a control channel (CDC-encapsulated RNDIS RPC) with bulk data transport and a notification endpoint.
- `struct f_rndis` embeds `struct gether`, interface IDs, host MAC, vendor/manufacturer metadata, `struct rndis_params *`, and notify endpoint/request state with `atomic_t notify_count`.
- Descriptor sets model the usual RNDIS shape: IAD, ACM-like control interface, data interface, interrupt notification endpoint, and bulk IN/OUT endpoints for FS/HS/SS. Configfs also supports OS descriptors when `cdev->use_os_string` is enabled.
- Control plane: `rndis_setup()` handles `SEND_ENCAPSULATED_COMMAND` and `GET_ENCAPSULATED_RESPONSE`; `rndis_command_complete()` parses host commands via `rndis_msg_parser()`, while `rndis_response_available()` / `rndis_response_complete()` send and coalesce RESPONSE_AVAILABLE notifications.
- Data plane: `rndis_add_header()` prepends RNDIS packet headers for TX, `rndis_rm_hdr` is used for RX unwrap, and `rndis_set_alt()` activates control and data interfaces, configures endpoints by speed, forces `is_zlp_ok = false`, calls `gether_connect()`, and binds filter state into `rndis_params`.
- `rndis_open()` / `rndis_close()` report link state and bitrate to the RNDIS engine. `rndis_disable()` uninitializes RNDIS, disconnects Ethernet, and disables the notify endpoint.
- Integration role: depends heavily on `u_ether`, `u_rndis`, and `rndis.h`; configfs attributes are mostly macro-generated (`dev_addr`, `host_addr`, `qmult`, `ifname`, `class`, `subclass`, `protocol`); `rndis_borrow_net()` lets another owner supply the netdev.
- Risks/study notes: bind mutates global static descriptors and strings; correct netdev attach/detach depends on `bind_count`/`borrowed_net`; the comment explicitly notes that “early activation” before a nonzero packet filter is architecturally awkward; notification lifetime is manually managed.

## `sources/bpf-next/drivers/usb/gadget/function/f_serial.c`
- Purpose: implements a minimal vendor-specific USB serial function using `gserial`, with no control protocol beyond raw bulk IN/OUT traffic.
- `struct f_gser` is small: embedded `gserial`, assigned interface ID, and allocated serial line number.
- Descriptors are a single vendor-class interface with two bulk endpoints across FS/HS/SS. A single string table exposes “Generic Serial”.
- Runtime behavior is centered in `gser_set_alt()`: on activation/reset it disconnects any existing session, configures endpoints by speed, then calls `gserial_connect()`. `gser_disable()` disconnects; `gser_resume()` / `gser_suspend()` forward power-management events into `gserial`.
- `gser_bind()` lazily allocates a global string ID, allocates one interface ID and endpoint pair, mirrors endpoint addresses into HS/SS descriptors, and assigns descriptor tables.
- Configfs integration uses `struct f_serial_opts`; attributes expose `port_num` and, when `CONFIG_U_SERIAL_CONSOLE` is enabled, a `console` toggle wired to `gserial_set_console()` / `gserial_get_console()`.
- Instance lifecycle is straightforward: `gser_alloc_inst()` reserves a serial line with `gserial_alloc_line()`, `gser_unbind()` disconnects before freeing descriptors, and `DECLARE_USB_FUNCTION_INIT(gser, ...)` registers the function.
- Risks/study notes: mutable global descriptors/string IDs mean multi-instance behavior relies on serialized bind paths; there is no class-standard host interoperability story, so host driver support is external; unlike OBEX, this function does include SuperSpeed descriptors.

## `sources/bpf-next/drivers/usb/gadget/function/f_sourcesink.c`
- Purpose: test/compliance gadget that continuously sources data IN and sinks data OUT, optionally validating payload patterns and exercising control-transfer paths.
- `struct f_sourcesink` stores bulk and optional isochronous endpoints, current altsetting, data pattern mode, isoc timing/packet/burst parameters, and queue depths/buffer sizes.
- Descriptors define one interface with alt `0` (bulk only) and alt `1` (bulk + isoc), with FS/HS/SS endpoint tables and SS companion descriptors. Strings expose “source and sink data”.
- `sourcesink_bind()` allocates one interface ID and endpoint set, clamps configuration (`bulk_maxburst`, `isoc_interval`, `isoc_mult`, `isoc_maxburst`), fills descriptor fields from instance options, and can degrade gracefully by removing the alt-1 descriptor slice if the controller lacks isoc endpoints.
- Runtime I/O is fully queued: `enable_source_sink()` configures/enables endpoints by speed and `source_sink_start_ep()` prequeues `bulk_qlen` / `iso_qlen` requests. `source_sink_complete()` validates OUT data (`check_read_data()`), regenerates IN patterns (`reinit_write_data()`), and resubmits requests indefinitely.
- `sourcesink_setup()` implements two vendor-specific ep0 tests (`0x5b` write-buffer fill, `0x5c` read-buffer echo) using the composite ep0 request buffer.
- Configfs exposes many tunables (`pattern`, `isoc_interval`, `isoc_maxpacket`, `isoc_mult`, `isoc_maxburst`, `bulk_buflen`, `bulk_maxburst`, `bulk_qlen`, `iso_qlen`), all guarded so they cannot change once instances are in use.
- Integration role: primarily a gadget-controller test vehicle; depends on `g_zero.h`, helper request alloc/free wrappers, and `lb_modinit()` / `lb_modexit()` for additional loopback support.
- Risks/study notes: descriptor arrays are global and are mutated/nullified when isoc endpoints are unavailable, which can affect later instances; pattern mismatches intentionally halt the OUT endpoint; the comment notes ep0 control-write data remains in the shared request buffer.

## `sources/bpf-next/drivers/usb/gadget/function/f_subset.c`
- Purpose: exposes a simple Ethernet-over-bulk gadget using the CDC Ethernet data model but packaged as “CDC Subset” / SAFE-like MDLM descriptors for host-driver compatibility.
- `struct f_gether` embeds `struct gether` and a fixed-size ASCII MAC string buffer used for the CDC Ethernet descriptor string.
- Descriptor layout is one COMM-class interface with MDLM header/detail descriptors, an Ethernet functional descriptor, and bulk IN/OUT endpoints across FS/HS/SS. Strings name the function and carry the host MAC address.
- `geth_set_alt()` is simple: disconnect if already active, configure both bulk endpoints by speed, then call `gether_connect()`. `geth_disable()` just disconnects.
- `geth_bind()` attaches/registers the shared netdev on first bind, allocates strings and one interface ID, autoconfigures endpoints, mirrors endpoint addresses into HS/SS descriptors, assigns descriptor tables, and increments `bind_count`.
- Configfs behavior is mostly generated by `USB_ETHERNET_CONFIGFS_ITEM*` macros; visible attributes are `dev_addr`, `host_addr`, `qmult`, and `ifname`. `geth_alloc()` exports the host MAC in CDC string form via `gether_get_host_addr_cdc()` and sets `DEFAULT_FILTER`.
- Integration role: lighter-weight alternative to RNDIS, backed by the common `gether` link layer from `u_ether.h` / `u_gether.h`.
- Risks/study notes: relies on mutable global descriptors/strings; network attach/detach correctness depends on `bind_count` and `bound`; there is no control-plane logic, so interoperability depends entirely on host recognition of the SAFE/MDLM descriptor styling.

## `sources/bpf-next/drivers/usb/gadget/function/f_tcm.c`
- Purpose: implements a target-backed USB mass-storage gadget that can speak either Bulk-Only Transport (BOT/BBB) or USB Attached SCSI (UAS), with configfs/target-core integration.
- The file spans four concerns: BOT transport, UASP transport, target-fabric operations, and gadget-function plumbing. `TPG_INSTANCES` is fixed to `1`, so only one function instance can be associated with a target portal group at a time.
- BOT path: `bot_prepare_reqs()` allocates the CBW/data/CSW requests and primes command reception; `bot_cmd_complete()` parses CBWs through `bot_submit_command()`; `bot_send_read_response()`, `bot_send_write_request()`, and `bot_send_status()` implement data/status phases; `usbg_bot_setup()` handles `GET_MAX_LUN` and `BULK_RESET`.
- UASP path: per-stream resources are allocated by `uasp_prepare_reqs()`, command IUs are consumed by `uasp_cmd_complete()` / `usbg_submit_command()`, and responses flow through `uasp_send_read_response()`, `uasp_send_write_request()`, `uasp_send_status_response()`, and `uasp_send_tm_response()`. Active tags are tracked in `fu->stream_hash` to detect overlapped commands.
- Shared command execution bridges into target core: `get_cmd_dir()` maps SCSI opcodes to DMA direction, `usbg_submit_cmd()` / `usbg_submit_tmr()` submit work to LIO, and the `usbg_ops` `target_core_fabric_ops` table wires USB transport callbacks into target-core session/lun/command handling.
- Configfs/fabric side: WWN and TPG creation/destruction are implemented by `usbg_make_tport()`, `usbg_make_tpg()`, `usbg_drop_tpg()`, and `tcm_usbg_make_nexus()` / `tcm_usbg_drop_nexus()`. The visible configfs attribute is `nexus`, which creates/drops the initiator nexus.
- Gadget side: one interface exposes altsetting `USB_G_ALT_INT_BBB` for BOT and `USB_G_ALT_INT_UAS` for UASP, with FS/HS/SS descriptor sets. `tcm_set_alt()` defers reconfiguration through a work item and returns `USB_GADGET_DELAYED_STATUS`; `tcm_delayed_set_alt()` tears down the old transport, brings up the new one, and calls `usb_composite_setup_continue()`.
- Risks/study notes: transport state machines are highly asynchronous and manually manage request/data-buffer lifetime; overlap detection in UASP is timing-sensitive and includes a 1 ms wait to reduce false positives; BOT can wedge the IN endpoint on bad CBWs; several comments explicitly assume per-command stage sequencing and would need re-evaluation if concurrency changes.
