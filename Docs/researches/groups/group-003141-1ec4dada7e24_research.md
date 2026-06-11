## `sources/bpf-next/drivers/rpmsg/qcom_glink_rpm.c`
- Purpose: Qualcomm GLINK transport backend over RPM message RAM, bridging shared-memory FIFOs plus mailbox/IRQ into `qcom_glink_native`.
- Important symbols: `rpm_toc{,_entry}` describe a 256-byte TOC trailer in message RAM; `glink_rpm_pipe` wraps `qcom_glink_pipe` with MMIO `head/tail/fifo`; `glink_rpm` holds IRQ, mailbox, and the native GLINK instance.
- Core logic: `glink_rpm_{rx,tx}_*` implement ring-buffer accessors; `glink_rpm_tx_write()` enforces 4-byte header alignment and pads messages to 8-byte boundaries; `glink_rpm_parse_toc()` locates RX/TX FIFO descriptors by `RPM_RX_FIFO_ID`/`RPM_TX_FIFO_ID`.
- Dependencies/integration: DT property `qcom,rpm-msg-ram`, IRQ from OF, mailbox framework, and `qcom_glink_native_probe()/remove()/rx()`. Probe wires pipe callbacks, resets local `tx_pipe.head` and `rx_pipe.tail`, then hands both pipes to the native GLINK layer.
- Risks: probe unconditionally zeroes shared head/tail state, so attach semantics assume ownership/reset is safe. TOC parsing tolerates invalid individual entries and only hard-fails if RX/TX descriptors remain missing. No TX-space reserve is applied here, so correctness depends on native GLINK respecting backend capacity.
- Study notes: compare with `qcom_glink_smem.c`; both implement the same `qcom_glink_pipe` contract with different shared-memory discovery/allocation rules.

## `sources/bpf-next/drivers/rpmsg/qcom_glink_smem.c`
- Purpose: GLINK transport backend using Qualcomm SMEM rather than a fixed RPM message-RAM TOC.
- Important symbols: `qcom_glink_smem` is a standalone device-like edge object; `glink_smem_pipe` holds little-endian head/tail pointers, FIFO pointer, and backpointer to the SMEM edge. SMEM item IDs `478/479/480` are hard-coded transport descriptor/TX/RX allocations.
- Core logic: RX FIFO handle is fetched lazily in `glink_smem_rx_avail()`. TX capacity subtracts `FIFO_FULL_RESERVE` and `TX_BLOCKED_CMD_RESERVE`. `glink_smem_tx_write()` writes header+payload, aligns head to 8 bytes, then uses `wmb()` before publishing the new head.
- Dependencies/integration: relies on `qcom_smem_alloc/get()`, OF `qcom,remote-pid`, IRQ + mailbox, and `qcom_glink_native_probe()` with `GLINK_FEATURE_INTENT_REUSE`. `qcom_glink_smem_register()`/`unregister()` are exported for other Qualcomm code to create/destroy an edge.
- Risks: RX FIFO acquisition failure only logs and returns 0 available bytes, which can degrade into silent receive starvation. Descriptor size is fixed at 32 bytes; any firmware format drift is rejected. Cleanup relies on `device_unregister()` after `device_register()`, so partial-registration paths matter.
- Study notes: unlike the RPM backend, this one allocates SMEM items when missing and exposes a library-style registration API instead of a platform driver.

## `sources/bpf-next/drivers/rpmsg/qcom_glink_ssr.c`
- Purpose: RPMsg client implementing the GLINK SSR cleanup handshake used around subsystem restart.
- Important symbols: `do_cleanup_msg` and `cleanup_done_msg` are the protocol payloads; `glink_ssr` holds `rpmsg_endpoint`, notifier block, sequence number, and completion. `ssr_notifiers` is a global blocking notifier chain.
- Core logic: `qcom_glink_ssr_notify()` broadcasts a stopped-subsystem name. Each registered instance sends `GLINK_SSR_DO_CLEANUP`, increments `seq_num`, then waits up to `HZ` for a matching `GLINK_SSR_CLEANUP_DONE` in `qcom_glink_ssr_callback()`.
- Dependencies/integration: hooks into RPMsg (`rpmsg_driver` named `"glink_ssr"`) and exports a notifier entry point for remoteproc-side code (`<linux/remoteproc/qcom_rproc.h>`).
- Risks: `name_len` uses `strlen(ssr_name)` even though `name` is only 32 bytes and may be truncated by `strscpy()`, so payload metadata can diverge from payload contents. Blocking notifier callbacks wait synchronously for up to 1 second, which can stall restart sequencing.
- Study notes: this file is protocol glue, not transport logic. Sequence validation is the main correctness guard.

## `sources/bpf-next/drivers/rpmsg/qcom_glink_trace.h`
- Purpose: tracepoint definitions for GLINK native protocol traffic.
- Important symbols: `TRACE_SYSTEM qcom_glink`; events for version exchange, open/close/open_ack/close_ack, intent lifecycle, tx data, read notifications, and signal updates. `trace_qcom_glink_*_{tx,rx}` macros wrap each event with a fixed direction boolean.
- Dependencies/integration: includes `linux/tracepoint.h` and `qcom_glink_native.h`; intended for inclusion by GLINK implementation files so `trace/define_trace.h` emits tracepoint code.
- Risks: several `TP_PROTO` arguments are `size_t` but stored as `u32`, so large values would truncate. Print formats often use `%d` for unsigned fields.
- Study notes: useful as a protocol map when reading `qcom_glink_native` users; the event names mirror on-wire commands closely.

## `sources/bpf-next/drivers/rpmsg/qcom_smd.c`
- Purpose: Qualcomm SMD shared-memory transport, channel discovery, and RPMsg backend in one file.
- Important symbols: `qcom_smd_edge` models one remote processor edge with mailbox/syscon IPC, IRQ, channel list, allocation bitmaps, and scan/state work items. `qcom_smd_channel` models one packet channel with SMEM info blocks, FIFOs, locks, waitqueues, callback state, and endpoint link. `smd_channel_info{,_word}` plus the GET/SET macros abstract byte- vs word-aligned metadata layouts.
- Core logic: `qcom_channel_scan_worker()` walks SMEM allocation tables, filters packet channels for the current edge, and creates channel objects. `qcom_channel_state_worker()` registers/unregisters `rpmsg_device`s as remote state transitions into/out of open. `qcom_smd_channel_intr()` handles state changes, packet framing (`SMD_PACKET_HEADER_LEN`), receive delivery, and `fBLOCKREADINTR` flow signaling. `__qcom_smd_send()` is the blocking/nonblocking transmit path.
- Dependencies/integration: depends on Qualcomm SMEM, mailbox or syscon/regmap IPC, OF-described edges, RPMsg core (`rpmsg_device_ops` and `rpmsg_endpoint_ops`), and child rpmsg devices/control devices. `qcom_smd_register_edge()`/`unregister_edge()` are exported; the platform driver registers every child edge under `compatible = "qcom,smd"`.
- Risks: `qcom_channel_state_worker()` sets `channel->registered = true` after calling `qcom_smd_create_device(channel)` without checking its return, so failed registration can desynchronize internal state. `qcom_smd_probe()` ignores `qcom_smd_register_edge()` failures for individual child nodes. Receive callbacks assume the endpoint callback is valid once channel state is open; that is protected by lock discipline, but it is tightly coupled.
- Study notes: this is both discovery plane and data plane. Read it as three layers: edge setup, channel lifecycle/handshake, and RPMsg endpoint ops.

## `sources/bpf-next/drivers/rpmsg/rpmsg_char.c`
- Purpose: `/dev/rpmsg*` endpoint character devices for userspace message exchange.
- Important symbols: `rpmsg_eptdev` holds the cdev/device, backing `rpmsg_device`, endpoint pointer, SKB receive queue, waitqueue, optional `default_ept` reuse, and flow-control flags. `rpmsg_ept_cb()` queues inbound messages; `rpmsg_ept_flow_cb()` reports remote flow-control changes.
- Core logic: open either reuses the channel’s default endpoint or creates a fresh endpoint, then attaches callbacks. `read_iter()` blocks on queued SKBs, `write_iter()` copies user data into a kernel buffer and sends with `rpmsg_sendto()`/`rpmsg_trysendto()`, `poll()` combines receive readiness, flow updates, and backend TX readiness, and `ioctl()` exposes flow-control plus endpoint destruction.
- Dependencies/integration: built on RPMsg core APIs and `rpmsg_internal.h`; probe binds to rpmsg services `"rpmsg-raw"` and `"rpmsg_chrdev"`. Child endpoint devices can also be created by the control device path.
- Risks: reads are message-based but not preserving leftovers; if userspace reads fewer bytes than `skb->len`, the rest of that message is dropped. `RPMSG_SET_INCOMING_FLOWCONTROL` assumes a live endpoint. Removal nulls `rpdev` and wakes waiters, so user-visible errors transition from `-ENETRESET`/`-EPIPE`.
- Study notes: `default_ept` is the key distinction between “channel default endpoint exposed as a char device” and “dynamically created endpoint char device.”

## `sources/bpf-next/drivers/rpmsg/rpmsg_char.h`
- Purpose: small internal header abstracting endpoint char-device helpers behind `CONFIG_RPMSG_CHAR`.
- Important symbols: `rpmsg_chrdev_eptdev_create()` and `rpmsg_chrdev_eptdev_destroy()`, plus `-ENXIO` inline stubs when the feature is disabled.
- Dependencies/integration: used by `rpmsg_ctrl.c` and any transport/control code that wants to instantiate or tear down endpoint devices without direct knowledge of the char-driver implementation.
- Risks: callers must handle `-ENXIO` at runtime when `CONFIG_RPMSG_CHAR` is off.
- Study notes: pure build-time interface boundary; no state or ABI here.

## `sources/bpf-next/drivers/rpmsg/rpmsg_core.c`
- Purpose: RPMsg bus/core implementation plus exported wrapper APIs.
- Important symbols: `rpmsg_class`, `rpmsg_bus`, `rpmsg_register_device{,_override}()`, `rpmsg_unregister_device()`, and the thin wrappers around backend endpoint/channel ops (`rpmsg_send*`, `rpmsg_create_ept`, `rpmsg_set_flow_control`, `rpmsg_get_mtu`, etc.).
- Core logic: device matching is by service name or OF match, with `driver_override` support. `rpmsg_dev_probe()` optionally auto-creates a default endpoint when the driver provides a callback, updates `rpdev->src` to the assigned endpoint address, runs driver probe, then optionally announces channel creation. Remove reverses announce/remove/endpoint teardown.
- Dependencies/integration: all backends implement the ops defined in `rpmsg_internal.h`; all RPMsg clients/drivers bind through this bus. Sysfs attributes (`name`, `src`, `dst`, `announce`, `driver_override`, `modalias`) live here.
- Risks: pseudo-devices registered with `driver_override` intentionally overwrite `rpdev->id.name` in `rpmsg_register_device_override()`, which matters for control/name-service binding. Wrappers return mixed error conventions depending on op presence (`-ENXIO`, `-EOPNOTSUPP`, or 0).
- Study notes: this file defines the bus contract; transport files mostly provide the ops tables that feed it.

## `sources/bpf-next/drivers/rpmsg/rpmsg_ctrl.c`
- Purpose: `/dev/rpmsg_ctrl*` control-plane device for creating endpoints or backend channels from userspace.
- Important symbols: `rpmsg_ctrldev` with backing `rpmsg_device`, cdev/device, and `ctrl_lock`. `rpmsg_ctrldev_ioctl()` handles `RPMSG_CREATE_EPT_IOCTL`, `RPMSG_CREATE_DEV_IOCTL`, and `RPMSG_RELEASE_DEV_IOCTL`.
- Core logic: userspace passes `struct rpmsg_endpoint_info`, which is translated into `rpmsg_channel_info`. Create-endpoint calls `rpmsg_chrdev_eptdev_create()`. Create/release-device delegate to backend `rpmsg_create_channel()` / `rpmsg_release_channel()`.
- Dependencies/integration: depends on RPMsg core and rpmsg-char helpers. The driver has no ID table; backends bind it by registering pseudo-devices with driver override `"rpmsg_ctrl"`.
- Risks: ioctl copies `rpmsg_endpoint_info` from userspace before validating the command, so every supported ioctl expects that payload shape. Removal serializes against ioctls, then destroys all child endpoint devices.
- Study notes: this is the userspace entry point for “out-of-band” endpoint/channel management; it complements rather than replaces `rpmsg_char.c`.

## `sources/bpf-next/drivers/rpmsg/rpmsg_internal.h`
- Purpose: internal RPMsg contracts for this directory.
- Important symbols: `struct rpmsg_device_ops` and `struct rpmsg_endpoint_ops` define the backend vtables; `to_rpmsg_device()` / `to_rpmsg_driver()` helpers; inline `rpmsg_ctrldev_register_device()` binds a pseudo-device to `"rpmsg_ctrl"`.
- Dependencies/integration: included by RPMsg core, transports, and in-tree helper drivers.
- Risks: comments mark several ops optional, and core wrappers surface different failure codes for missing ops; backend/client code must not assume feature completeness.
- Study notes: best quick reference for what a backend must supply before reading `virtio_rpmsg_bus.c` or Qualcomm backends.

## `sources/bpf-next/drivers/rpmsg/rpmsg_ns.c`
- Purpose: RPMsg name-service pseudo-driver for dynamic channel discovery/destruction announcements.
- Important symbols: `rpmsg_ns_register_device()` forces NS addresses and driver override `"rpmsg_ns"`. `rpmsg_ns_cb()` consumes `struct rpmsg_ns_msg` and maps it into `rpmsg_create_channel()` or `rpmsg_release_channel()`.
- Core logic: validates fixed message size, forcibly null-terminates the remote name, logs create/destroy, sets `dst` from the remote-announced address, and materializes or removes a channel on the parent transport device.
- Dependencies/integration: used by transports that support name service, notably virtio RPMsg when `VIRTIO_RPMSG_F_NS` is negotiated.
- Risks: only basic validation is done; remote names/addresses are trusted beyond size and termination. Local source address stays `RPMSG_ADDR_ANY`, so backend address assignment remains transport-specific.
- Study notes: this file turns wire-level service advertisements into actual `rpmsg_device` lifecycle events.

## `sources/bpf-next/drivers/rpmsg/virtio_rpmsg_bus.c`
- Purpose: virtio transport backend for RPMsg, including endpoint registry, buffer management, channel creation, name service, and control pseudo-device support.
- Important symbols: `virtproc_info` owns the virtio device, RX/TX virtqueues, coherent buffer pool, endpoint IDR, TX lock, and send waitqueue. `rpmsg_hdr` is the wire header. `virtio_rpmsg_channel` wraps `rpmsg_device` with a `virtproc_info` backpointer.
- Core logic: `__rpmsg_create_ept()` allocates endpoints and assigns local addresses via IDR, reserving addresses below 1024. `__rpmsg_create_channel()` de-duplicates `(name,src,dst)` tuples and registers new `rpmsg_device`s. `rpmsg_send_offchannel_raw()` uses fixed-size 512-byte buffers, optionally blocks up to 15 seconds for TX space, fills the header, and submits the outbuf. RX completion looks up the destination endpoint, kref-protects it, invokes the callback under `cb_lock`, and recycles the receive buffer.
- Dependencies/integration: depends on virtio, DMA-coherent memory, RPMsg core, and optionally name-service support via `VIRTIO_RPMSG_F_NS`. Probe always adds a control pseudo-device and conditionally adds a name-service pseudo-device.
- Risks: TX buffer management is intentionally simplistic; if `virtqueue_add_outbuf()` fails after a buffer is acquired, the comment notes that the buffer is effectively lost for future TX reuse. MTU is rigidly capped by the fixed 512-byte buffer size. No flow-control endpoint op is implemented, so generic flow-control ioctls are unsupported on this transport.
- Study notes: this is the most complete RPMsg backend in the subset and a good reference for how the core hooks are expected to behave.

## `sources/bpf-next/drivers/rtc/Kconfig`
- Purpose: configuration source for the RTC subsystem and its drivers.
- Important symbols/configuration: `RTC_CLASS` gates the subsystem and selects `RTC_LIB`; `RTC_HCTOSYS`, `RTC_HCTOSYS_DEVICE`, `RTC_SYSTOHC`, `RTC_SYSTOHC_DEVICE`, `RTC_DEBUG`, `RTC_NVMEM`, and `RTC_LIB_KUNIT_TEST` define core behavior. Interface symbols include `RTC_INTF_SYSFS`, `RTC_INTF_PROC`, `RTC_INTF_DEV`, and `RTC_INTF_DEV_UIE_EMUL`.
- Dependencies/integration: this file decides whether RTC core pieces such as `class.c` and `dev.c` are built, and which driver objects from `drivers/rtc/Makefile` are eligible. Many entries select secondary frameworks like `NVMEM`, `REGMAP_*`, `WATCHDOG_CORE`, or `IRQ_DOMAIN`.
- Risks: defaults vary by architecture and related subsystem config, so behavior is highly build-dependent. Some symbols document compatibility traps, notably `RTC_DRV_DS1307_CENTURY`.
- Study notes: treat it as the feature matrix for the RTC core and the authoritative source of module names/help text for the driver list.

## `sources/bpf-next/drivers/rtc/Makefile`
- Purpose: RTC build manifest.
- Important symbols/configuration: `ccflags-$(CONFIG_RTC_DEBUG) := -DDEBUG`; `rtc-core-y := class.o interface.o`; optional `rtc-core-*` fragments add `nvmem.o`, `dev.o`, `proc.o`, and `sysfs.o`. `obj-$(CONFIG_RTC_LIB_KUNIT_TEST)` enables the test object.
- Dependencies/integration: maps Kconfig symbols to objects/modules and distinguishes the composite `rtc-core.o` from standalone driver objects.
- Risks: object names do not always mirror config names (`RTC_DRV_BBNSM -> rtc-nxp-bbnsm.o`, `RTC_DRV_POLARFIRE_SOC -> rtc-mpfs.o`), which matters when tracing built artifacts or module names.
- Study notes: the “Keep the list ordered” comment is real maintenance intent; this file is the quickest way to confirm which source file implements a given RTC config symbol.

## `sources/bpf-next/drivers/rtc/class.c`
- Purpose: RTC base class, lifecycle management, managed registration, and optional system-time synchronization hooks.
- Important symbols: `rtc_class`, `rtc_allocate_device()`, `devm_rtc_allocate_device()`, `__devm_rtc_register_device()`, and deprecated `devm_rtc_device_register()`. `rtc_device_get_id()` honors OF aliases; `rtc_device_get_offset()` computes expanded time ranges from `start-year`.
- Core logic: allocates `rtc_device`, initializes locks, waitqueues, timerqueue, AIE/UIE/PIE timers, default features, and char-device metadata. Registration validates ops/features, initializes alarm state, prepares `/dev/rtcN`, adds proc entry, logs registration, and optionally runs `rtc_hctosys()` on the configured device. PM hooks snapshot RTC/system deltas and inject sleep time on resume.
- Dependencies/integration: works with `rtc-core.h` helpers, proc/dev registration, and the global RTC class. It is the root lifecycle path for RTC drivers.
- Risks: char-device add failure is non-fatal, so an RTC can register without `/dev/rtcN`. Range expansion via `start-year` only works when drivers provide meaningful `range_min`/`range_max`. HCTOSYS only applies to the configured device name.
- Study notes: this file defines the managed-driver pattern for RTCs; userspace ABI details live in `dev.c`.

## `sources/bpf-next/drivers/rtc/dev.c`
- Purpose: `/dev/rtcN` character-device ABI implementation.
- Important symbols: `rtc_dev_open/read/poll/ioctl/release`, `rtc_dev_prepare()`, and `rtc_dev_init()`. Under `CONFIG_RTC_INTF_DEV_UIE_EMUL`, `rtc_uie_task()` and `rtc_uie_timer()` emulate update interrupts by polling the RTC.
- Core logic: open enforces single-user access with `RTC_DEV_BUSY`; read blocks on `irq_queue` until legacy IRQ data arrives; poll reports readable IRQ state; ioctl implements generic RTC time/alarm/periodic/update/alarm-enable/parameter operations and only falls back to driver `ops->ioctl` last. Release disables repeating IRQ/UIE state and clears the busy flag.
- Dependencies/integration: depends on RTC core helpers (`rtc_read_time`, `rtc_set_alarm`, `rtc_irq_set_state`, `rtc_update_irq_enable`, etc.) and is only included when `RTC_INTF_DEV` is enabled in Kconfig/Makefile.
- Risks: reads consume and clear `irq_data`, so applications that under-read semantics may lose event aggregation detail. UIE emulation is polling-based and can be expensive. ABI behavior can vary depending on how much a specific driver implements in `rtc_class_ops`.
- Study notes: this is the concrete legacy/user ABI layer; map ioctls here before diving into individual RTC drivers.
