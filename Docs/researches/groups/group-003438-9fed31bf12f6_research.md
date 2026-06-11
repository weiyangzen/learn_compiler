## `sources/bpf-next/drivers/usb/host/xhci-dbgcap.c`
- Purpose: implements xHCI Debug Capability (DbC) controller-side lifecycle, DMA/ring/context setup, request queuing, event polling, sysfs control, and PM suspend/resume.
- Important symbols: `xhci_dbc_mem_init()`/`xhci_dbc_mem_cleanup()`, `dbc_ep_queue()`, `xhci_dbc_do_handle_events()`, `dbc_handle_xfer_event()`, `xhci_alloc_dbc()`/`xhci_dbc_remove()`, and the sysfs attributes (`dbc`, IDs, strings, protocol, poll interval).
- Dependencies: xHCI core ring/context helpers from `xhci.h`, tracepoints, DMA coherent allocations, runtime PM, delayed work, and the TTY-facing `dbc_driver` callbacks provided by `xhci-dbgtty.c`.
- Integration role: this is the hardware-facing DbC engine; it allocates a tiny private xHCI context/ring world, drives the DbC state machine (`DS_DISABLED`..`DS_CONFIGURED`), and notifies the higher-layer driver on configure/disconnect.
- Risks/study notes: bulk transfers assume `count_trbs(...) == 1`; completion paths intentionally drop `dbc->lock`; STALL handling preserves some requests to keep HW/SW TRB sync; sysfs stores are mostly allowed only in `DS_DISABLED`; event handling is polling-based rather than interrupt-driven, so `poll_interval` affects latency and CPU use.

## `sources/bpf-next/drivers/usb/host/xhci-dbgcap.h`
- Purpose: declares the DbC MMIO register layout, software state structures, constants, and public entry points.
- Important symbols/config: `struct dbc_regs`, `struct dbc_info_context`, `struct xhci_dbc`, `struct dbc_request`, `enum dbc_state`, `DBC_CTRL_*`, `DBC_PORTSC_*`, `DBC_PROTOCOL`, default VID/PID/device revision, and `dbc_ep_dma_direction()`.
- Dependencies: Linux TTY/kfifo headers, xHCI types from surrounding headers, and `CONFIG_USB_XHCI_DBGCAP` for stub-vs-real API exposure.
- Integration role: this is the ABI contract between the DbC core and the TTY glue; it also encodes the exact register/descriptor format written to hardware.
- Risks/study notes: `BULK_OUT == 0` / `BULK_IN == 1` is baked into endpoint arrays and DMA direction; descriptor/string length macros matter for hardware-visible layout; many helpers are thin bitfield encoders, so spec alignment matters more than local readability.

## `sources/bpf-next/drivers/usb/host/xhci-dbgtty.c`
- Purpose: exposes DbC as a dynamic `ttyDBC*` serial device, with request pools for RX/TX and translation between tty buffers and DbC bulk endpoints.
- Important symbols: `struct dbc_port`, `dbc_start_tx()`, `dbc_start_rx()`, `dbc_read_complete()`, `dbc_write_complete()`, `xhci_dbc_tty_register_device()`/`_unregister_device()`, and `dbc_tty_ops`.
- Dependencies: tty core, tty flip buffer, `idr` minor allocation, `kfifo`, and DbC request APIs from `xhci-dbgcap.c`.
- Integration role: registers a tty device only when DbC reaches configured state, unregisters it on disconnect, and owns the per-port request pools (`read_pool`, `read_queue`, `write_pool`).
- Risks/study notes: RX buffering is split between direct copy and tasklet deferral; `tx_boundary` deliberately preserves tty write boundaries across TRBs and can make later writes return `0` until drained; the driver is globally limited to 64 minors; follow pool/list transitions to understand lifetime.

## `sources/bpf-next/drivers/usb/host/xhci-debugfs.c`
- Purpose: builds debugfs visibility for xHCI registers, rings, contexts, ports, stream state, and root-port bandwidth data.
- Important symbols: `xhci_debugfs_regset()`, `xhci_debugfs_extcap_regset()`, ring/context show helpers, `xhci_debugfs_create_slot()`/`_endpoint()`/`_stream_files()`, and the writable port debugfs file that accepts `"compliance"`.
- Dependencies: debugfs/seq_file, xHCI TRB/context decode helpers, extended capability scanning, and PM-assisted bandwidth queries.
- Integration role: this is operator/diagnostic plumbing; it mirrors controller internal state into per-controller and per-device debugfs trees and follows slot/endpoint lifetime.
- Risks/study notes: some debugfs nodes mutate hardware state (`portsc` compliance write); private pointers must stay aligned with slot/endpoint teardown; protocol capability register dumping adjusts register count dynamically from PSI count.

## `sources/bpf-next/drivers/usb/host/xhci-debugfs.h`
- Purpose: defines debugfs register offsets, naming helpers, and small private structs used by the debugfs implementation.
- Important symbols/config: `REG_*` offset constants, `dump_register()`, `struct xhci_regset`, `struct xhci_file_map`, `struct xhci_ep_priv`, `struct xhci_slot_priv`, and `CONFIG_DEBUG_FS` stubs.
- Dependencies: `linux/debugfs.h` and xHCI private types referenced through pointers.
- Integration role: shared metadata layer for `xhci-debugfs.c`; callers use it to build consistent register-set and per-slot/per-endpoint debugfs nodes.
- Risks/study notes: offset tables are effectively a hardware ABI mirror; mismatches here silently corrupt debug output rather than core behavior.

## `sources/bpf-next/drivers/usb/host/xhci-ext-caps.c`
- Purpose: scans xHCI extended capabilities and, for Intel vendor caps, instantiates an auxiliary `intel_xhci_usb_sw` platform device used for USB role switching.
- Important symbols: `xhci_create_intel_xhci_sw_pdev()`, `xhci_ext_cap_init()`, `USB_SW_DRV_NAME`, `USB_SW_RESOURCE_SIZE`, and the Cherryview-specific `role_switch_props`.
- Dependencies: platform device framework, firmware property API, PCI device IDs, xHCI quirks, and the extended-capability iterator from `xhci-ext-caps.h`.
- Integration role: bridges vendor-specific xHCI capability space into a separate child platform device, registered only when the host quirk requests it.
- Risks/study notes: resource window size is hardcoded; Cherryview gets a managed software node with `sw_switch_disable`; cleanup relies on `devm_add_action_or_reset()` rather than manual remove paths.

## `sources/bpf-next/drivers/usb/host/xhci-ext-caps.h`
- Purpose: centralizes extended-capability IDs, register field macros, a few controller command/status constants, and the inline capability walker.
- Important symbols/config: `XHCI_EXT_CAPS_*`, `XHCI_HCC_EXT_CAPS()`, PSI parsing macros (`XHCI_EXT_PORT_*`), Intel SPR shadow constants, and `xhci_find_next_ext_cap()`.
- Dependencies: `linux/io.h` for `readl()`, and all xHCI users that need capability scanning or protocol PSI parsing.
- Integration role: shared low-level definition header used by memory setup, hub code, debugfs, and vendor-cap handlers.
- Risks/study notes: `xhci_find_next_ext_cap()` skips the `start` capability itself and returns byte offsets derived from dword pointers; callers must handle `0` as both “not found” and invalid MMIO read termination.

## `sources/bpf-next/drivers/usb/host/xhci-histb.c`
- Purpose: platform glue driver for HiSilicon STB xHCI controllers, handling clocks, reset, PHY/pipe register tuning, probe/remove, and suspend/resume.
- Important symbols: `struct xhci_hcd_histb`, `xhci_histb_config()`, `xhci_histb_host_enable()`/`_disable()`, `xhci_histb_probe()`, and the `xhci_histb_overrides.reset = xhci_histb_setup`.
- Dependencies: DT properties (`phys-names`, `usb2-lpm-disable`, `usb3-lpm-capable`, `imod-interval-ns`), common xHCI core setup, clocks/resets, runtime PM, and shared HCD creation.
- Integration role: owns SoC-specific bring-up before generic xHCI initialization; after setup it hands off to the standard primary/shared HCD path.
- Risks/study notes: probe fixes DMA to 32-bit, assumes named clocks/resets exist, and contains strict unwind ordering; PHY tuning is property-driven and writes magic register values; PM resume may re-enable clocks before generic `xhci_resume()`.

## `sources/bpf-next/drivers/usb/host/xhci-hub.c`
- Purpose: implements xHCI roothub behavior: hub/BOS descriptors, port status translation, port feature control, suspend/resume, test mode, compliance handling, and some USB4 tunnel detection.
- Important symbols: `xhci_create_usb3x_bos_desc()`, `xhci_port_state_to_neutral()`, `xhci_hub_control()`, `xhci_hub_status_data()`, `xhci_bus_suspend()`/`_resume()`, and helpers around link state, port power, remote wake, and resume timing.
- Dependencies: usbcore hub request semantics, xHCI port register helpers, extended-cap parsing, timers/completions, quirk flags, and endpoint-doorbell helpers.
- Integration role: this is the main adapter between usbcore’s roothub API and raw xHCI port state; almost every port-level policy funnels through here.
- Risks/study notes: many paths intentionally drop/reacquire `xhci->lock` around waits or ACPI calls; status synthesis hides internal xHCI-only states from usbcore; compliance/test-mode paths are invasive; quirk handling materially changes behavior, so read switches in `xhci_hub_control()` with the quirk bits in mind.

## `sources/bpf-next/drivers/usb/host/xhci-mem.c`
- Purpose: allocates and frees core xHCI memory objects: TRB rings, contexts, stream arrays, interrupters/event rings, scratchpads, virtual devices, and root-hub port metadata.
- Important symbols: `xhci_ring_alloc()`/`xhci_ring_free()`/`xhci_ring_expansion()`, `xhci_alloc_virt_device()`, `xhci_setup_addressable_virt_dev()`, `xhci_endpoint_init()`, stream allocation/mapping helpers, `xhci_setup_port_arrays()`, and `xhci_mem_init()`/`xhci_mem_cleanup()`.
- Dependencies: DMA pools/coherent memory, radix tree stream mapping, USB endpoint descriptors, debugfs slot teardown, extended protocol capability parsing, and many xHCI quirk flags.
- Integration role: foundational allocator/bootstrap for the whole driver; higher layers assume these objects encode the hardware-visible topology correctly.
- Risks/study notes: failure unwinds are deep and cross many ownership domains; stream-to-TRB mapping depends on segment DMA alignment and radix-tree keys; duplicate port protocol entries and vendor quirks are normalized here; best reading order is ring primitives, then contexts/streams, then port arrays, then `xhci_mem_init()`.

## `sources/bpf-next/drivers/usb/host/xhci-mtk-sch.c`
- Purpose: MediaTek-specific periodic bandwidth scheduler that computes and programs endpoint scheduling metadata for HS/FS/LS/SS traffic, especially split transactions behind TTs.
- Important symbols: `create_sch_ep()`, `setup_sch_info()`, `check_sch_bw()`, `alloc_sch_portion_of_frame()`, `alloc_sch_microframes()`, `load_ep_bw()`, TT helpers (`find_tt()`, `drop_tt()`), and the hook entry points `xhci_mtk_add_ep()`, `xhci_mtk_check_bandwidth()`, `xhci_mtk_reset_bandwidth()`.
- Dependencies: `xhci-mtk.h` private scheduler structs, xHCI endpoint contexts, USB TT topology, and vendor use of endpoint-context `reserved[0/1]` fields as scheduler output.
- Integration role: wraps generic add/drop/check-bandwidth flows and writes MTK-specific packet/count/offset/repeat state into endpoint contexts before generic bandwidth validation commits.
- Risks/study notes: policy is heavily hardware-specific and encodes USB split-transaction assumptions directly; `decode_ep()` uses a static buffer for logging; TT bookkeeping must stay balanced with endpoint lifecycle; the key flow is add endpoint -> build `sch_ep` -> `xhci_mtk_check_bandwidth()` -> write reserved fields.
