## `sources/bpf-next/drivers/usb/misc/uss720.c`
- Purpose: USB-to-parallel-port driver for Lucent USS720-based cables, exposing a `parport` implementation over USB control and bulk transfers.
- Important symbols: `struct parport_uss720_private` caches device/register state and owns async request list; `struct uss720_async_request` wraps control URBs plus completion/refcounting; `get_1284_register`/`set_1284_register` implement IEEE1284 register access; `change_mode` switches ECR modes (`ECR_PS2`, `ECR_EPP`, `ECR_ECP`, etc.); `parport_uss720_ops` binds Linux parport callbacks to USB transport.
- Dependencies/integration: depends on USB core, parport core, URBs, completions, spinlocks, and `parport_register_port`; probe selects altsetting 2, initializes device registers, registers a parport, and advertises ECP only when enough endpoints exist.
- Risks/study notes: async control path mixes refcounts, linked-list tracking, and timeout-based cleanup; several operations use cached `priv->reg[]` rather than fresh reads; error handling often degrades to `-EIO`; bulk paths assume fixed endpoint numbers 1/2; interrupt support is mostly indirect through async register reads rather than dedicated USB interrupt URBs.

## `sources/bpf-next/drivers/usb/misc/yurex.c`
- Purpose: character-device USB driver for the Meywa-Denki/KAYAC YUREX device, supporting reads of a 64-bit counter and writes of simple command packets.
- Important symbols: `struct usb_yurex` owns interrupt/control URBs, DMA-coherent buffers, wait queue, async notification state, and `bbu` counter; command constants (`CMD_READ`, `CMD_SET`, `CMD_LED`, etc.) define a small device protocol; `yurex_interrupt` parses inbound reports and updates `bbu`; `yurex_write` formats outbound HID `SET_REPORT` control messages.
- Dependencies/integration: integrates with USB class-driver minor allocation via `usb_register_dev`, exposes `file_operations` (`open/read/write/fasync/release`), uses HID class control requests, and notifies readers via `SIGIO` plus wait queues.
- Risks/study notes: write path has protocol-sensitive byte packing and waits for `CMD_ACK` or timeout; disconnect path poisons URBs and flips `disconnected` under `io_mutex`; parser assumes fixed 8-byte reports and only lightly validates payload shape; `yurex_probe` allocates coherent DMA buffers and must unwind several staged resources cleanly.

## `sources/bpf-next/drivers/usb/mon/Kconfig`
- Purpose: Kconfig entry enabling the USB monitor subsystem as built-in or module.
- Important symbols/configuration: `config USB_MON` is `tristate` and documents usbmon as a traffic capture layer between function drivers and HCDs.
- Dependencies/integration: no explicit `depends on`; selected object is wired by the matching `Makefile`.
- Risks/study notes: enabling this adds observability surfaces that can expose sensitive USB traffic; help text points to `Documentation/usb/usbmon.rst` for ABI usage.

## `sources/bpf-next/drivers/usb/mon/Makefile`
- Purpose: build recipe for the usbmon subsystem.
- Important symbols/configuration: `usbmon-y := mon_main.o mon_stat.o mon_text.o mon_bin.o`; `obj-$(CONFIG_USB_MON) += usbmon.o`.
- Dependencies/integration: object aggregation shows the subsystem is split into registration/core, stats, text ABI, and binary ABI.
- Risks/study notes: build is simple; configuration surface is entirely controlled by `CONFIG_USB_MON`.

## `sources/bpf-next/drivers/usb/mon/mon_bin.c`
- Purpose: binary usbmon userspace ABI, including ring-buffer capture, character device, mmap support, and ioctl-based fetch/flush/stat operations.
- Important symbols: `struct mon_bin_hdr` is the user-visible per-event header; `struct mon_reader_bin` owns a per-open ring buffer and reader hooks; `mon_bin_event` serializes URB submit/complete/error data; `MON_IOCX_GET`, `MON_IOCX_MFETCH`, `MON_IOCG_STATS`, and compat variants define the control ABI.
- Dependencies/integration: hooks into monitor core through `mon_reader` callbacks, exposes `/dev` nodes via `class_register`/`cdev_add`, and depends on USB URB internals, scatterlists, wait queues, `poll`, `mmap`, and compat pointer translation.
- Risks/study notes: heavy concurrency between producer callbacks and reader/ioctl/mmap consumers is managed with `b_lock` plus `fetch_lock`; ring buffer stores variable-size events with alignment and optional filler packets for contiguous mmap consumers; captured data may be truncated, flagged unavailable (`'D'`, `'Z'`, etc.), or dropped under pressure (`cnt_lost`); correctness depends on careful header/data size accounting and wrap handling.

## `sources/bpf-next/drivers/usb/mon/mon_main.c`
- Purpose: usbmon core lifecycle and bus/reader registry, bridging USB core monitor callbacks to per-bus and global readers.
- Important symbols: global `mon_lock`, pseudo-bus `mon_bus0`, `mon_reader_add`/`mon_reader_del`, `mon_submit`/`mon_submit_error`/`mon_complete`, notifier `mon_nb`, and `mon_bus_init`/`mon_dissolve`.
- Dependencies/integration: registers `usb_mon_operations` with USB core, tracks `usb_bus` add/remove notifications, and initializes both text and binary frontends for each bus.
- Risks/study notes: monitor enable/disable is driven by reader counts and `ubus->monitored`; refcounting on `struct mon_bus` allows readers to outlive bus removal temporarily; teardown paths explicitly handle dissolved buses and potential outstanding opens.

## `sources/bpf-next/drivers/usb/mon/mon_stat.c`
- Purpose: lightweight debugfs-style stats reader for usbmon internals.
- Important symbols: `struct snap` stores a one-shot formatted snapshot; `mon_stat_open` renders `nreaders`, `cnt_events`, and `cnt_text_lost`; `mon_fops_stat` exposes the read-only file.
- Dependencies/integration: uses `inode->i_private` to receive a `mon_bus *` from creator code in `mon_text.c`.
- Risks/study notes: comments explicitly note it reads counters without deeper locking discipline; intended as a debugging aid rather than a strict, synchronized stats interface.

## `sources/bpf-next/drivers/usb/mon/mon_text.c`
- Purpose: text-format usbmon frontend, maintaining per-open event queues and rendering human-readable USB traffic lines.
- Important symbols: `struct mon_event_text` captures a bounded snapshot of URB metadata, setup bytes, ISO descriptors, and first `DATA_MAX` bytes of payload; `struct mon_reader_text` owns event queue, slab cache, wait queue, and print buffer; `mon_text_event` enqueues events from monitor callbacks; `mon_text_read_t`/`mon_text_read_u` emit the two text formats.
- Dependencies/integration: registers per-bus debugfs files (`%dt`, `%du`, `%ds`), depends on `mon_reader_add/del`, slab caches, wait queues, `debugfs`, and USB URB metadata.
- Risks/study notes: capture is intentionally lossy and bounded (`EVENT_MAX`, `DATA_MAX`, `ISODESC_MAX`); producers run under bus lock and may be called in interrupt context, so allocations use `GFP_ATOMIC`; formatting is staged through an internal print buffer to support partial reads.

## `sources/bpf-next/drivers/usb/mon/usb_mon.h`
- Purpose: shared internal declarations for usbmon core, reader abstraction, and frontend registration.
- Important symbols: `struct mon_bus` tracks bus linkage, readers, debugfs/class devices, and counters; `struct mon_reader` is the callback carrier used by text/bin frontends; prototypes expose add/remove, bus lookup, and frontend init/add/del entry points.
- Dependencies/integration: includes only generic kernel types plus forward references to USB structures, keeping it usable across the usbmon implementation files.
- Risks/study notes: locking rules are partly encoded in comments rather than types; `mon_bus0` is a special global bus with semantics different from real buses.

## `sources/bpf-next/drivers/usb/mtu3/Kconfig`
- Purpose: configuration for the MediaTek MTU3 dual-role USB controller driver and its mode variants.
- Important symbols/configuration: `config USB_MTU3` gates the driver; choice block selects `HOST`, `GADGET`, or `DUAL_ROLE`; `USB_MTU3_DUAL_ROLE` selects `USB_ROLE_SWITCH`; `USB_MTU3_DEBUG` enables `DEBUG` logging.
- Dependencies/integration: depends on MediaTek or `COMPILE_TEST`, requires USB and/or gadget support depending on mode, and optionally integrates with EXTCON.
- Risks/study notes: mode choice changes compiled feature set materially; host-only and gadget-only help text explicitly warns about regressing the opposite role.

## `sources/bpf-next/drivers/usb/mtu3/Makefile`
- Purpose: build composition for the MTU3 driver family.
- Important symbols/configuration: `ccflags-$(CONFIG_USB_MTU3_DEBUG) += -DDEBUG`; trace object gets include-path override; object list is split by tracing, host, gadget, dual-role, and debugfs feature toggles.
- Dependencies/integration: `mtu3_plat.o` is always included; host/gadget/dr/debugfs objects appear only when corresponding Kconfig symbols are enabled.
- Risks/study notes: object selection mirrors the Kconfig matrix closely; missing features are compiled out via object omission plus stubs in headers.

## `sources/bpf-next/drivers/usb/mtu3/mtu3.h`
- Purpose: primary internal header for MTU3 controller, gadget endpoints/requests, OTG switching, and common register helper APIs.
- Important symbols: core state structs `ssusb_mtk`, `mtu3`, `mtu3_ep`, `mtu3_request`, `mtu3_fifo_info`, `mtu3_gpd_ring`, and `otg_switch_mtk`; enums describe speed, ep0 state, and forced dual-role mode; inline helpers wrap register access and container conversions.
- Dependencies/integration: pulls in clock, PHY, regulator, extcon, gadget, OTG, and role-switch APIs, plus local register/QMU headers.
- Risks/study notes: many fields are shared across host/gadget/OTG paths, so lifetime and locking discipline matter; comments around `qmu_gpd` document ABI-like descriptor layout changes for newer hardware (`MTU3_TRUNK_VERS_1003`).

## `sources/bpf-next/drivers/usb/mtu3/mtu3_core.c`
- Purpose: gadget-side hardware bring-up, interrupt handling, FIFO allocation, endpoint configuration, and controller initialization/teardown.
- Important symbols: `ep_fifo_alloc/free`, `mtu3_device_enable/disable`, `mtu3_start/stop`, `mtu3_config_ep`, `mtu3_hw_init`, `mtu3_irq`, and `ssusb_gadget_init/exit/suspend/resume`.
- Dependencies/integration: depends on `mtu3_qmu_*`, gadget setup/cleanup callbacks, platform IRQ/resource helpers, runtime PM hooks, and many register definitions from `mtu3_hw_regs.h`.
- Risks/study notes: FIFO allocator uses bitmaps with power-of-two segment rounding; speed change ISR mutates ep0 maxpacket and connection state; threaded IRQ registration uses only a thread handler (`NULL` hard IRQ, `IRQF_ONESHOT`); hardware-version branching (`gen2cp`) changes endpoint CSR field encoding and DMA capabilities.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_debug.h`
- Purpose: debugfs/tracing interface declarations with feature-guarded stubs.
- Important symbols: `struct mtu3_regset`, `struct mtu3_file_map`, `ssusb_dev_debugfs_init`, `ssusb_dr_debugfs_init`, root create/remove helpers, and `mtu3_dbg_trace`.
- Dependencies/integration: compiles into no-op inline stubs when `CONFIG_DEBUG_FS` or `CONFIG_TRACING` are disabled.
- Risks/study notes: this file is purely glue, but it centralizes optional instrumentation surfaces used throughout the MTU3 implementation.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_debugfs.c`
- Purpose: debugfs exposure for MTU3 registers, endpoint state, QMU descriptors, probe registers, and manual dual-role controls.
- Important symbols: register tables (`mtu3_ippc_regs`, `mtu3_dev_regs`, `mtu3_csr_regs`, `mtu3_prb_regs`), show helpers like `mtu3_ep_used_show`, file-ops for endpoint/probe files, and dual-role write handlers `ssusb_mode_write`/`ssusb_vbus_write`.
- Dependencies/integration: attaches under a per-device debugfs root created in `mtu3_plat.c`; calls into `ssusb_mode_switch` and `ssusb_set_vbus`; uses `debugfs_create_file_aux` to pair display logic with metadata.
- Risks/study notes: several files are writable and directly poke controller registers or switch roles/VBUS, so they are powerful debugging interfaces; many show paths read controller state under `mtu->lock`, but writes rely on caller discipline and hardware tolerance.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_dr.c`
- Purpose: dual-role switching logic between host and gadget modes, including extcon, USB role switch, debugfs-triggered manual switching, and VBUS control.
- Important symbols: `ssusb_mode_sw_work` performs actual role transitions; `ssusb_set_mode` queues work; `ssusb_set_force_mode` manipulates IDDIG override bits; `ssusb_extcon_register` and `ssusb_role_sw_register` bind external role-control sources.
- Dependencies/integration: coordinates host and gadget halves via `ssusb_host_*`, `mtu3_start/stop`, `ssusb_set_vbus`, runtime PM, extcon, and USB role-switch framework.
- Risks/study notes: transitions are asynchronous and serialized through a work item; port 0 is special-cased as the only DRD-capable port; default-role handling differs between extcon, role-switch, and manual modes; forcing mode toggles low-level U2 control bits directly.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_dr.h`
- Purpose: compile-time interface boundary between platform code and optional host/gadget/dual-role subfeatures.
- Important symbols: declarations for host init/suspend/resume, gadget init/suspend/resume, OTG switch setup, mode switch, VBUS control, and force-mode control; inactive configurations get inline stubs.
- Dependencies/integration: lets `mtu3_plat.c` and other shared code call feature hooks without scattering `#ifdef`s.
- Risks/study notes: behavior depends strongly on Kconfig; stubbed returns can make unsupported roles appear operational at call sites unless the caller already validated mode.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_gadget.c`
- Purpose: USB gadget/UDC implementation for non-ep0 endpoints, request lifecycle, endpoint enable/disable, queue/dequeue, stalls, wakeup, pullup, and gadget-driver binding.
- Important symbols: `mtu3_req_complete`, `nuke`, `mtu3_ep_enable/disable`, `mtu3_gadget_queue`, `mtu3_gadget_ep_set_halt`, `mtu3_gadget_ops`, and state helpers like `stop_activity` and `mtu3_state_reset`.
- Dependencies/integration: integrates with gadget core (`usb_add_gadget_udc`, `usb_gadget_map_request`, `usb_gadget_giveback_request`), QMU transfer helpers, runtime PM, and controller start/stop routines.
- Risks/study notes: callbacks intentionally drop and reacquire `mtu->lock` around gadget giveback and driver callbacks; request lengths are capped by GPD hardware limits; queue/dequeue paths depend on QMU state and may return `-EAGAIN`/`-ESHUTDOWN`; disconnect/reset behavior is split between logical gadget state and hardware softconnect state.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_gadget_ep0.c`
- Purpose: endpoint 0 state machine for control transfers, standard request handling, setup/data/status phases, stalls, and USB test mode handling.
- Important symbols: `enum mtu3_g_ep0_state` usage via `decode_ep0_state`, `ep0_handle_setup`, `ep0_tx_state`, `ep0_rx_state`, `ep0_get_status`, `ep0_handle_feature`, and `mtu3_ep0_isr`; `mtu3_test_packet` supports HS test mode.
- Dependencies/integration: delegates non-core requests to gadget driver `setup`, uses PIO FIFO access helpers, depends on gadget core request objects and controller register semantics for EP0CSR bits.
- Risks/study notes: ep0 logic is timing- and state-sensitive; delayed status is tracked explicitly via `mtu->delayed_status`; several paths special-case zero-length control transfers, wedged/stalled states, and test-mode entry; ISR both parses SETUP and completes queued control requests.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_host.c`
- Purpose: host-side glue for MTU3/xHCI integration, port power/mode control, wakeup register programming, and child-platform-device creation.
- Important symbols: wakeup register/version constants, `ssusb_wakeup_of_property_parse`, `ssusb_wakeup_set`, `ssusb_host_enable/disable`, `ssusb_host_suspend/resume`, and `ssusb_host_init/exit`.
- Dependencies/integration: manipulates IPPC registers, uses syscon/regmap for SoC-specific wakeup glue, populates child devices with `of_platform_populate`, and coordinates VBUS with OTG state.
- Risks/study notes: wakeup handling is highly SoC-version-specific; port masks can disable selected U2/U3 ports; host setup assumes port0 is the OTG-capable port and powers VBUS accordingly; suspend/resume paths may skip port0 depending on current DRD role.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_hw_regs.h`
- Purpose: consolidated register offsets and bitfield macros for MTU3 device, endpoint, USB2/USB3 MAC, IPPC, QMU, and capability registers.
- Important symbols: register namespaces (`U3D_*`, `SSUSB_*`), endpoint CSR helpers, QMU interrupt/address helpers, device speed/address macros, LTSSM/common USB interrupt bits, and IP power/reset/port control fields.
- Dependencies/integration: foundational ABI for all MTU3 C files; newer hardware compatibility is partly expressed through paired old/new field helpers like `TX_MAX_PKT`/`RX_MAX_PKT`.
- Risks/study notes: correctness of nearly every hardware operation depends on these definitions; some fields are write-one-to-clear or mode-sensitive, so misuse in callers would be subtle.

## `sources/bpf-next/drivers/usb/mtu3/mtu3_plat.c`
- Purpose: platform-driver entry point for MTU3, handling resource discovery, clocks/regulators/PHYs, power management, DR mode selection, submodule init, and suspend/resume orchestration.
- Important symbols: `ssusb_check_clocks`, PHY/resource init helpers, `get_ssusb_rscs`, `mtu3_probe`, `mtu3_remove`, `mtu3_suspend_common`, `mtu3_resume_common`, and `mtu3_pm_ops`.
- Dependencies/integration: ties together host, gadget, and DR switch modules; uses device tree properties (`phys`, wakeup syscon, port masks, `usb-role-switch`, `enable-manual-drd`, `extcon`), runtime PM, wake IRQ support, and debugfs root setup.
- Risks/study notes: probe order matters: resources, debugfs root, runtime PM, controller reset, then role-specific init; `dr_mode` may be overridden by compile-time-only host/gadget configs; suspend waits for controller IP sleep before powering off PHYs/clocks, and resumes must re-enable clocks/PHYs before role-specific restart.
