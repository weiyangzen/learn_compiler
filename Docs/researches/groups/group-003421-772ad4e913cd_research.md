## `sources/bpf-next/drivers/usb/gadget/legacy/inode.c`
- Purpose: implements `gadgetfs`, a userspace-facing filesystem that exposes EP0 as `/dev/gadget/$CHIP` and non-control endpoints as files, letting userspace configure descriptors, handle control requests, and perform sync/AIO endpoint I/O.
- Important symbols/config: `struct dev_data` owns EP0/device state, event queue, descriptors, gadget binding, and ep0 scratch/request state; `struct ep_data` tracks each endpoint file, descriptor pair, request, and state; state machines are `enum ep0_state` and `enum ep_state`; `default_uid/default_gid/default_perm` are module params controlling created inode ownership/mode.
- Dependencies/integration: bridges VFS (`file_operations`, mount/superblock lifecycle) with the USB gadget core (`usb_gadget_driver`, `usb_ep_*`, `usb_gadget_register_driver()`); delegates unknown EP0 requests to userspace through `usb_gadgetfs_event` and per-endpoint descriptor writes.
- Risks: heavy lock/state interaction across `dev->lock`, endpoint mutexes, wait queues, and async completion paths; event queue is tiny (`N_EVENT=5`) and can discard older events; several comments acknowledge races around setup aborts and concurrent EP0 readers; endpoint configuration trusts userspace-provided descriptors apart from basic shape checks.
- Study notes: trace `dev_config()` -> `gadgetfs_bind()` -> `activate_ep_files()` for bring-up, `gadgetfs_setup()` for kernel-vs-userspace EP0 handling split, and `ep_{read,write}_iter()`/`ep_aio*()` for data-path behavior and cancellation semantics.

## `sources/bpf-next/drivers/usb/gadget/legacy/mass_storage.c`
- Purpose: thin legacy composite wrapper that instantiates the `mass_storage` USB function and exposes it as a standalone gadget driver.
- Important symbols/config: `msg_device_desc` sets default VID/PID and one configuration; `mod_data` plus `FSG_MODULE_PARAMETERS()` expose file-backed storage parameters; `fsg_num_buffers` is compile-time or debug-file configurable buffering depth.
- Dependencies/integration: entirely depends on `f_mass_storage.h` helpers such as `fsg_config_from_params()`, `fsg_common_set_*()`, `fsg_common_create_luns()`, and composite helpers like `usb_get_function_instance("mass_storage")`, `usb_add_config()`, `usb_add_function()`.
- Risks: wrapper owns OTG descriptor allocation and mass-storage common cleanup ordering; failure paths must remove LUNs, buffers, and function instances in the right order; `f_msg`/`fi_msg` are global singleton state, so this is module-global not multi-instance.
- Study notes: focus on `msg_bind()` and `msg_do_config()`; the real transport/protocol logic is intentionally not here.

## `sources/bpf-next/drivers/usb/gadget/legacy/multi.c`
- Purpose: legacy multifunction composite gadget combining serial ACM, storage, and either CDC ECM and/or RNDIS networking into one device with multiple configurations.
- Important symbols/config: `device_desc` uses composite/MISC class codes; configuration numbers are conditionally compiled (`MULTI_RNDIS_CONFIG_NUM`, `MULTI_CDC_CONFIG_NUM`); storage setup mirrors `g_mass_storage` via `fsg_mod_data` and `fsg_num_buffers`.
- Dependencies/integration: pulls in `u_serial`, `u_ecm`, optional `u_rndis`/`rndis`, `u_ether`, and `f_mass_storage`; `multi_bind()` creates function instances, optionally shares one netdev between ECM and RNDIS, allocates strings/OTG descriptors, and registers the compiled-in configurations.
- Risks: many global `fi_*`/`f_*` pointers and split cleanup labels make lifetime handling easy to get wrong; dual ECM+RNDIS mode has special shared-netdev behavior that is non-obvious; compiled behavior changes materially with `CONFIG_USB_G_MULTI_CDC` and `CONFIG_USB_G_MULTI_RNDIS`.
- Study notes: read `multi_bind()` first, then `rndis_do_config()`/`cdc_do_config()` to see per-configuration function composition and error unwinding.

## `sources/bpf-next/drivers/usb/gadget/legacy/ncm.c`
- Purpose: standalone gadget wrapper for the `ncm` USB Ethernet function.
- Important symbols/config: `device_desc` publishes CDC class defaults; `strings_dev` are dynamic; `ncm_config_driver` is a single self-powered configuration.
- Dependencies/integration: uses `u_ether` and `u_ncm`; `gncm_bind()` gets the `ncm` function instance, configures MAC/qmult through `f_ncm_opts`, assigns string IDs, optionally builds OTG descriptors, and adds the configuration.
- Risks: single global `f_ncm_inst`/`f_ncm`; limited logic here means correctness depends on function-layer behavior; only minimal cleanup is present, so bind error paths are worth verifying if extended.
- Study notes: key path is `gncm_bind()` plus `ncm_do_config()`; compare with `multi.c` to see the simpler single-function case.

## `sources/bpf-next/drivers/usb/gadget/legacy/nokia.c`
- Purpose: composite gadget for Nokia N900 “PC-Suite Mode”, combining ACM, ECM, optional Phonet/OBEX, and mass storage across two power-profile configurations.
- Important symbols/config: hard-coded Nokia VID/PID/version; `fsg_mod_data` sets two removable LUNs and disables stalls; two configurations differ mainly in `bmAttributes`/`MaxPower`.
- Dependencies/integration: function instances come from `acm`, `ecm`, optional `phonet`, two `obex`, and `mass_storage`; `nokia_bind_config()` assembles one configuration and caches function pointers separately for config 1 vs config 2 so unbind can release both copies.
- Risks: very stateful global pointer set (`f_*_cfg1`, `f_*_cfg2`, `fi_*`) and partial-optional functions increase cleanup complexity; some missing functions are tolerated with debug logs, so runtime composition can vary; bind error recovery is long and fragile.
- Study notes: study `nokia_bind()` for instance creation/storage setup, then `nokia_bind_config()` for how one function instance can back multiple configuration-specific `usb_function` objects.

## `sources/bpf-next/drivers/usb/gadget/legacy/printer.c`
- Purpose: standalone printer gadget wrapper around the `printer` USB function.
- Important symbols/config: module params `iSerialNum`, `iPNPstring`, and `qlen`; descriptor defaults use NetChip VID/PID; `printer_cfg_driver` is one self-powered configuration.
- Dependencies/integration: uses `u_printer.h`; `printer_bind()` obtains `"printer"` function instance, fills `f_printer_opts` (`minor`, queue length, PnP string), assigns dynamic strings/OTG descriptors, and adds the function to the configuration.
- Risks: PnP string ownership is partly delegated to printer cleanup when dynamically duplicated; global `fi_printer`/`f_printer` again imply module-global singleton assumptions.
- Study notes: useful example of function-option setup before `usb_get_function()` and of passing module parameters into a function instance.

## `sources/bpf-next/drivers/usb/gadget/legacy/raw_gadget.c`
- Purpose: exposes a low-level misc-device API (`/dev/raw-gadget`) for userspace-controlled gadget emulation, including EP0 control handling, endpoint enable/disable, endpoint I/O, and bus event delivery.
- Important symbols/config: `struct raw_dev` owns driver registration state, EP0 flags, event queue, and endpoint table; `struct raw_ep` wraps endpoint state/request; `raw_event_queue` is a semaphore-backed FIFO; IOCTL handlers implement the UAPI from `uapi/linux/usb/raw_gadget.h`.
- Dependencies/integration: bridges miscdevice/file-ioctl interfaces to `usb_gadget_driver` callbacks (`gadget_bind/setup/disconnect/...`) and `usb_ep_*` primitives; `raw_ioctl_init()` builds a unique gadget driver name using `ida_alloc()`, then `raw_ioctl_run()` registers it against a chosen UDC.
- Risks: userspace controls descriptors and endpoint operations almost directly, so validation is essential but intentionally narrow; many operations transition device state under spinlock and then block or queue work outside it, so race analysis matters; queue overflow forces device failure state.
- Study notes: trace state machine `STATE_DEV_OPENED` -> `INITIALIZED` -> `REGISTERING` -> `RUNNING`; EP0 flow is `gadget_setup()` queues `USB_RAW_EVENT_CONTROL`, then userspace answers via `USB_RAW_IOCTL_EP0_{READ,WRITE,STALL}`.

## `sources/bpf-next/drivers/usb/gadget/legacy/serial.c`
- Purpose: legacy serial gadget driver that can expose one or more ports as CDC ACM, CDC OBEX, or vendor-specific `gser`.
- Important symbols/config: module params `use_acm`, `use_obex`, `n_ports`, and runtime-toggle `enable`; `device_desc` and `serial_config_driver` are finalized in `gserial_init()` based on mode; `enable_set()` allows probing/unregistering the composite driver at runtime.
- Dependencies/integration: depends on `u_serial`; `serial_register_ports()` repeatedly gets function instances (`"acm"`, `"obex"`, or `"gser"`) and adds them to one configuration; composite registration is done manually with `usb_composite_probe()` rather than `module_usb_composite_driver()`.
- Risks: arrays `fi_serial[]`/`f_serial[]` are bounded by `MAX_U_SERIAL_PORTS` but `n_ports` is a module parameter and validation is not shown here; runtime enable/disable path changes module lifecycle semantics and could interact with open TTY users unexpectedly.
- Study notes: read `gserial_init()` for descriptor/config selection and `serial_register_ports()` for multi-port composition and rollback.

## `sources/bpf-next/drivers/usb/gadget/legacy/tcm_usb_gadget.c`
- Purpose: ties the target-core-backed `"tcm"` USB function to a legacy composite gadget driver, enabling attach/detach when the function instance requests it.
- Important symbols/config: `usbg_device_desc`, string table, `fi_tcm`/`f_tcm`, and `usbg_driver`; `usb_target_gadget_init()` installs callbacks into `f_tcm_opts` so the function layer can trigger composite probe/unregister.
- Dependencies/integration: depends on `u_tcm.h`, target-core headers, and composite APIs; `usb_target_bind()` handles strings/config, `tcm_do_config()` adds the `tcm` function, and `usbg_attach()`/`usbg_detach()` are callback glue into the composite framework.
- Risks: unusual inversion of control, where the function instance decides when the composite driver attaches; no OTG/special descriptor handling here; global singleton `fi_tcm` means only one legacy attachment context.
- Study notes: the key design point is the callback registration on `f_tcm_opts`, not the tiny bind path itself.

## `sources/bpf-next/drivers/usb/gadget/legacy/webcam.c`
- Purpose: defines a legacy UVC webcam gadget with built-in YUY2 and MJPEG format/frame descriptors and configures the `uvc` function instance accordingly.
- Important symbols/config: module params `streaming_interval`, `streaming_maxpacket`, `streaming_maxburst`; large static descriptor graph for VC/VS headers, 360p/720p uncompressed and MJPEG frames, and `uvcg_streaming_header`.
- Dependencies/integration: uses `u_uvc.h` and `uvc_configfs.h`; `webcam_bind()` populates `f_uvc_opts` with endpoint parameters and descriptor lists, builds linked lists of formats/frames, assigns strings, and registers one configuration.
- Risks: many static descriptor objects and list insertions mean duplicate initialization across repeated bind/unbind cycles would merit scrutiny; hard-coded resolutions/bitrates are examples, not negotiated dynamically; no explicit OTG descriptor support in this wrapper.
- Study notes: `webcam_bind()` is the map from static descriptor constants to runtime `f_uvc_opts`; the descriptor tables are the main payload of this file.

## `sources/bpf-next/drivers/usb/gadget/legacy/zero.c`
- Purpose: “Gadget Zero” test driver exposing source/sink and loopback configurations for gadget-stack validation and remote-wakeup/OTG testing.
- Important symbols/config: module params cover config order (`loopdefault`), autoresume behavior, and `gzero_options` for bulk/iso queueing and packet sizing; two functions are instantiated, `"SourceSink"` and `"Loopback"`, each in its own configuration.
- Dependencies/integration: depends on `g_zero.h` function-option structs `f_ss_opts` and `f_lb_opts`; `zero_bind()` creates both function instances, copies module options into them, optionally builds OTG descriptors, and registers both configurations.
- Risks: suspend/resume timer logic (`autoresume_timer`) can actively wake the host and changes config wakeup attributes; two configurations share global function pointers and are added in configurable order, so host behavior can vary with `loopdefault`.
- Study notes: read `zero_bind()` for setup and `zero_suspend()`/`zero_autoresume()` for remote-wakeup test behavior; this is a good reference for multi-configuration composite structure.

## `sources/bpf-next/drivers/usb/gadget/u_f.c`
- Purpose: tiny gadget utility exporting `alloc_ep_req()` for endpoint request allocation with a buffer.
- Important symbols/config: `alloc_ep_req()` allocates `usb_request`, sets `req->length` to aligned size for OUT endpoints via `usb_ep_align()`, allocates `req->buf`, and frees the request on buffer allocation failure.
- Dependencies/integration: depends on `usb_ep_alloc_request()` and endpoint descriptor direction; exported with `EXPORT_SYMBOL_GPL` for reuse by other gadget/function code.
- Risks: only allocates, does not provide paired free helper; assumes `ep->desc` is valid enough for `usb_endpoint_dir_out(ep->desc)`.
- Study notes: useful to remember the OUT-endpoint alignment behavior, which is the only nontrivial logic here.

## `sources/bpf-next/drivers/usb/gadget/u_os_desc.h`
- Purpose: inline helpers for constructing Microsoft OS extended property descriptors in raw byte buffers.
- Important symbols/config: offset constants such as `USB_EXT_PROP_DW_SIZE`, type enums like `USB_EXT_PROP_UNICODE`/`_BINARY`, pointer helpers, and write helpers `usb_ext_prop_put_size/type/name/binary/unicode`.
- Dependencies/integration: uses unaligned little-endian stores and UTF-8 to UTF-16 conversion via `utf8s_to_utf16s()`; intended as shared utility for descriptor-building code elsewhere.
- Risks: callers must size buffers and pass correct `pnl`/`data_len`; helpers do not bounds-check and operate on raw offsets; Unicode helpers append terminating UTF-16 NULs based on caller-supplied lengths.
- Study notes: this is layout glue, not policy; map the constant offsets to the Microsoft OS descriptor binary format before using it.

## `sources/bpf-next/drivers/usb/gadget/udc/Kconfig`
- Purpose: Kconfig menu for USB peripheral controller (UDC) drivers, documenting supported hardware and their dependencies.
- Important symbols/config: top-level menu enumerates many integrated and discrete UDCs; notable relationships include `USB_SNP_CORE` selected by AMD/plat Synopsys variants, `USB_PXA25X_SMALL` auto-defaulting based on chosen gadget drivers, and nested `source` includes for `bdc`, `aspeed-vhub`, and `cdns2`.
- Dependencies/integration: this is the selection layer binding platform architecture options, DMA/OF/PCI dependencies, and libcomposite requirements to specific controller objects built in `udc/Makefile`.
- Risks: several help texts explicitly note that building a UDC as module forces gadget drivers to also be modular; default/selected options can subtly change memory footprint or driver availability.
- Study notes: useful for understanding why specific controller objects appear in the build and which subsystems gate them.

## `sources/bpf-next/drivers/usb/gadget/udc/Makefile`
- Purpose: build manifest for UDC core and controller-specific objects.
- Important symbols/config: `udc-core-y := core.o trace.o`; `obj-$(CONFIG_USB_GADGET) += udc-core.o`; each `CONFIG_USB_*` maps to a UDC object or subdirectory, with a few multi-object aggregates like `fsl_usb2_udc-y := fsl_udc_core.o`.
- Dependencies/integration: mirrors Kconfig symbol names directly; subdirectories `aspeed-vhub/`, `bdc/`, and `cdns2/` are delegated builds.
- Risks: object naming is the ABI between Kconfig and the build; missing or mismatched `CONFIG_` symbols here would silently drop drivers from the build.
- Study notes: use alongside `udc/Kconfig` to map configuration selections to emitted modules/objects.

## `sources/bpf-next/drivers/usb/gadget/udc/amd5536udc.h`
- Purpose: register map, bitfields, descriptor layouts, driver-private structs, and helper macros for the AMD5536/Synopsys-based UDC core.
- Important symbols/config: extensive register offsets and masks (`UDC_DEVCFG_*`, `UDC_EPCTL_*`, DMA descriptor status fields), request/device structs (`udc_request`, `udc_ep`, `udc`), module params (`use_dma`, `use_dma_ppb`, `use_dma_ppb_du`, `use_fullspeed`), and bitfield macros `AMD_ADDBITS`, `AMD_GETBITS`, `AMD_BIT`.
- Dependencies/integration: consumed by platform/PnP glue and the core controller implementation not shown here; embeds both PCI-specific and generic device fields, plus extcon/PHY support hooks.
- Risks: hardware-programming headers like this encode controller ABI directly, so wrong masks/offsets are catastrophic; `__attribute__((packed/aligned))` layout matters for DMA descriptors; many global module params alter DMA mode and speed behavior.
- Study notes: understand `struct udc`/`struct udc_ep` and the DMA descriptor bitfields first; they define the vocabulary for the unseen core implementation.

## `sources/bpf-next/drivers/usb/gadget/udc/amd5536udc_pci.c`
- Purpose: PCI front-end for the AMD5536 UDC, handling BAR mapping, IRQ setup, DMA pool init, and handoff to the shared core driver.
- Important symbols/config: singleton `static struct udc *udc`; `udc_pci_probe()` allocates `struct udc`, enables PCI, maps BAR0, requests IRQ, initializes register pointers, optionally sets up DMA pools, and calls `udc_probe(dev)`; `udc_pci_remove()` unregisters the gadget UDC and tears everything down.
- Dependencies/integration: depends on `amd5536udc.h` declarations and on core functions such as `udc_probe()`, `udc_remove()`, `init_dma_pools()`, `free_dma_pools()`, and `udc_irq()`; registers as a normal `pci_driver`.
- Risks: explicitly enforces one-device-only via global `udc`; remove path warns if a gadget driver is still attached; DMA alignment caveat in comments is operationally important for gadget clients using DMA mode.
- Study notes: good example of split controller design where bus glue is separate from reusable core logic.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/Kconfig`
- Purpose: Kconfig entry enabling the Aspeed virtual hub UDC driver.
- Important symbols/config: `USB_ASPEED_VHUB` is tristate, depends on `ARCH_ASPEED || COMPILE_TEST` and `USB_LIBCOMPOSITE`.
- Dependencies/integration: gates the subdirectory build in `aspeed-vhub/Makefile` and indicates the driver expects libcomposite/gadget infrastructure.
- Risks: none in code logic, but `USB_LIBCOMPOSITE` dependency means this is not a bare UDC-only option.
- Study notes: minimal but necessary build hook for AST2400/2500/2600 vHub support.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/Makefile`
- Purpose: build manifest for the Aspeed vHub UDC driver.
- Important symbols/config: `aspeed-vhub-y := core.o ep0.o epn.o dev.o hub.o`.
- Dependencies/integration: enabled by `CONFIG_USB_ASPEED_VHUB`; decomposition shows major subsystems: top-level core, EP0, generic endpoints, per-device management, and hub emulation.
- Risks: file split implies cross-file state coupling through shared `vhub.h`; build ordering is standard composite object aggregation.
- Study notes: useful roadmap for navigating the driver.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/core.c`
- Purpose: top-level Aspeed vHub controller support, including IRQ dispatch, hardware init/reset, DMA buffer allocation for EP0s, and platform-driver probe/remove.
- Important symbols/config: `ast_vhub_done()`/`ast_vhub_nuke()` manage request completion/cancellation; `ast_vhub_irq()` demuxes top-level IRQs to generic EPs, per-port device IRQs, hub EP0, and bus events; `ast_vhub_init_hw()` programs controller-wide registers; `ast_vhub_probe()` reads DT properties for port/endpoint counts and DMA mask selection.
- Dependencies/integration: depends on helpers from `vhub.h` and sibling modules (`ast_vhub_epn_ack_irq`, `ast_vhub_dev_irq`, `ast_vhub_ep0_handle_*`, `ast_vhub_init_dev`, `ast_vhub_init_hub`); registers as a `platform_driver` matched by DT compatibles.
- Risks: IRQ handler assumes `ep0_bufs` presence and uses a single controller lock for broad dispatch; hardware init directly toggles PHY/reset/descriptor-ring mode and per-port reset bits; partial probe failure falls back to `ast_vhub_remove()`, so cleanup correctness is central.
- Study notes: start here for controller shape, DT properties (`aspeed,vhub-downstream-ports`, `aspeed,vhub-generic-endpoints`), and top-level bus-event flow.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/dev.c`
- Purpose: manages each downstream virtual device/port exposed by the vHub, including gadget registration, port enable/disable, standard request handling, and endpoint allocation from the shared pool.
- Important symbols/config: `ast_vhub_dev_enable()/disable()` program per-port registers and interrupt masks; `ast_vhub_std_dev_request()` handles standard USB device/interface/endpoint requests before delegating to the gadget driver; `ast_vhub_udc_match_ep()` assigns unique endpoint numbers from the shared generic endpoint pool.
- Dependencies/integration: integrates with UDC core via `usb_add_gadget_udc()`, `usb_gadget_udc_reset()`, and `usb_gadget_ops`; depends on EP/hub helpers like `ast_vhub_update_epn_stall()`, `ast_vhub_device_connect()`, `ast_vhub_hub_wake_all()`, and `ast_vhub_alloc_epn()`.
- Risks: shared endpoint-pool allocation is custom because IN/OUT address overlap is not supported; device reset/start/stop paths must synchronize software and hardware enable state carefully; optional driver callbacks (`suspend`, `resume`) are invoked with lock dropping.
- Study notes: key conceptual point is that one hardware vHub exports multiple independent gadget UDCs, each backed by a per-port `usb_gadget` and a shared endpoint pool.

## `sources/bpf-next/drivers/usb/gadget/udc/aspeed-vhub/ep0.c`
- Purpose: EP0 state machine for both the root vHub control endpoint and each per-port gadget control endpoint.
- Important symbols/config: `ast_vhub_reply()` and `__ast_vhub_simple_reply()` emit control responses; `ast_vhub_ep0_handle_setup()` parses SETUP packets, handles standard hub/device requests, or delegates to the gadget driver; `ast_vhub_ep0_handle_ack()` advances token/data/status/stall states; `ast_vhub_ep0_queue()/dequeue()` implement the `usb_ep_ops` interface for EP0.
- Dependencies/integration: uses `ast_vhub_std_hub_request()`, `ast_vhub_class_hub_request()`, and `ast_vhub_std_dev_request()` for built-in request handling; queues gadget-driver responses by calling the EP0 `queue` op directly after setup processing.
- Risks: EP0 is a strict single-request state machine, so any stale queued request or state mismatch leads to warnings/stalls; several paths deliberately stall to recover hardware state; internal vs gadget-visible requests share the same queue object.
- Study notes: follow `ep0_state_token/data/status/stall` transitions and how IN vs OUT direction changes both the control register programming and the completion path.
