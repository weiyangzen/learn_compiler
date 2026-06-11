## `sources/bpf-next/drivers/usb/core/driver.c`
Purpose: usbcore’s driver-model glue for USB device drivers and interface drivers. It is not a hardware driver; it handles driver registration, matching, probing/unbinding, dynamic IDs, PM/autosuspend entry points, and bus-level callbacks via `usb_bus_type`.

Important symbols/configuration:
- Dynamic ID support: `usb_store_new_id()`, `usb_show_dynids()`, `remove_id_store()`, `usb_create_newid_files()`, `usb_free_dynids()`. Uses global `usb_dynids_lock` and per-driver `dynids.list`.
- Matching path: `usb_match_device()`, `usb_match_one_id_intf()`, `usb_match_one_id()`, `usb_match_id()`, `usb_device_match_id()`, `usb_driver_applicable()`, `usb_device_match()`.
- Probe/unbind path:
  - Device drivers: `usb_probe_device()`, `usb_unbind_device()`, `usb_register_device_driver()`, `usb_deregister_device_driver()`.
  - Interface drivers: `usb_probe_interface()`, `usb_unbind_interface()`, `usb_register_driver()`, `usb_deregister()`.
- Interface claiming helpers for multi-interface drivers: `usb_driver_claim_interface()`, `usb_driver_release_interface()`.
- PM/autosuspend under `#ifdef CONFIG_PM`: `usb_suspend*`, `usb_resume*`, `usb_runtime_*`, `usb_autosuspend_device()`, `usb_autoresume_device()`, `usb_autopm_*()`, USB2 hardware LPM helpers.
- Bus definition: `const struct bus_type usb_bus_type`.

Dependencies:
- Linux driver core: `driver_register()`, `device_attach()`, `device_release_driver()`, `driver_create_file()`, runtime PM APIs.
- USB core helpers from other files: `usb_generic_driver_*`, `usb_set_interface()`, `usb_disable_interface()`, `usb_enable_interface()`, LPM helpers, stream helpers, HCD endpoint flushing.
- Exports many symbols used by client USB drivers and layered frameworks.

Integration role:
- Central bridge between generic Linux device-driver binding and USB-specific semantics.
- Ensures interface/device authorization checks, autosuspend bookkeeping, LPM policy handling, and rebinding logic for reset/resume paths.
- `usb_bus_type.match` delegates interface-vs-device matching here; registration wires driver callbacks into the generic bus.

Risks:
- Probe/unbind paths are stateful and PM-sensitive; failures must restore runtime PM/LPM state correctly.
- Dynamic ID reprobe (`driver_attach()`) can trigger wide rebinding effects.
- `needs_binding`, `needs_altsetting0`, `condition`, and `reset_resume` flags create subtle lifecycle coupling across suspend/resume/reset.
- Autosuspend gating depends on correct per-interface usage counts and remote wakeup requirements.

Study notes:
- Read this as the top-level USB binding state machine.
- Separate device-driver handling from interface-driver handling; they share the same bus but have different match/probe rules.
- The PM section is effectively the contract usbcore enforces around driver `suspend/resume/reset_resume` support.

## `sources/bpf-next/drivers/usb/core/endpoint.c`
Purpose: creates per-endpoint sysfs devices and read-only attributes exposing USB endpoint descriptor data.

Important symbols/configuration:
- Private wrapper object: `struct ep_device { desc, udev, dev }`.
- Attribute generator macro: `usb_ep_attr(...)` for raw descriptor fields.
- Human-readable attributes:
  - `wMaxPacketSize_show()` via `usb_endpoint_maxp()`
  - `type_show()` via `usb_endpoint_type()`
  - `interval_show()` via `usb_decode_interval()`
  - `direction_show()` via endpoint direction helpers
- Registration/removal: `usb_create_ep_devs()`, `usb_remove_ep_devs()`.
- Device type: `usb_ep_device_type` with `ep_device_release()`.

Dependencies:
- Device model/sysfs: `device_register()`, `device_unregister()`, attribute groups.
- USB descriptor helper APIs from `<linux/usb.h>`.

Integration role:
- Adds endpoint nodes beneath parent USB device/interface sysfs objects so tooling can inspect endpoint descriptors without parsing raw descriptors manually.
- Stores backpointer in `usb_host_endpoint->ep_dev`.

Risks:
- Endpoint sysfs state is tied to descriptor lifetime; `endpoint->ep_dev` must be cleared on removal.
- Only visible state is descriptor-derived; no dynamic transfer/runtime statistics here.
- Naming uses endpoint address (`ep_%02x`), so study needs to distinguish direction/type from separate attributes.

Study notes:
- This file is small but useful for understanding what usbcore exposes to userspace.
- Good reference for how endpoint descriptor fields are interpreted into readable units.

## `sources/bpf-next/drivers/usb/core/file.c`
Purpose: manages the USB major character device, interface minor allocation, and creation of `/dev` nodes for USB class drivers using `usb_register_dev()`.

Important symbols/configuration:
- Global minor table: `usb_minors[MAX_USB_MINORS]` protected by `minor_rwsem`.
- Indirection open path: `usb_open()` swaps in the per-minor `file_operations` with `replace_fops()` and then delegates to the driver’s `open`.
- Character-device registration: `usb_major_init()`, `usb_major_cleanup()`.
- Sysfs/devtmpfs class: `const struct class usbmisc_class`, `usb_devnode()`.
- Driver-facing API: `usb_register_dev()`, `usb_deregister_dev()`.
- `CONFIG_USB_DYNAMIC_MINORS` changes allocation policy to pack from minor 0 instead of honoring `minor_base`.

Dependencies:
- Linux char-device core: `register_chrdev()`, `unregister_chrdev()`.
- Device core: `device_create()`, `device_destroy()`.
- USB interface state: `intf->minor`, `intf->usb_dev`.

Integration role:
- Lets interface drivers expose character devices under the shared USB major without each driver managing major/minor plumbing.
- Bridges usbcore interface objects to userspace-accessible device nodes and class metadata.

Risks:
- Minor allocation is global and capped at 256.
- Failure after reserving a minor must roll back `usb_minors[]` and `intf->minor`.
- `usb_open()` assumes the minor table entry is the authoritative dispatch source; stale entries would misroute opens.

Study notes:
- This is the legacy/shared char-device path for USB class drivers, not generic USB device access like `usbfs`.
- Useful to pair with drivers calling `usb_register_dev()` in probe/disconnect.

## `sources/bpf-next/drivers/usb/core/generic.c`
Purpose: implements the generic USB device driver (`usb_generic_driver`) for whole-device handling, mainly configuration selection, device-level bind fallback, and generic PM over root/non-root ports.

Important symbols/configuration:
- Descriptor classifiers: `is_rndis()`, `is_activesync()`, `is_audio()`, `is_uac3_config()`.
- Configuration chooser: `usb_choose_configuration()`.
  - Rejects configs exceeding `udev->bus_mA`.
  - Special-cases audio/UAC3 preference.
  - Skips Microsoft RNDIS/ActiveSync-first configs unless host support is built.
  - Prefers non-vendor-specific interface classes, else first viable config.
- Generic-device matching: `usb_generic_driver_match()`, `__check_for_non_generic_match()`.
- Generic device lifecycle: `usb_generic_driver_probe()`, `usb_generic_driver_disconnect()`.
- PM under `CONFIG_PM`: `usb_generic_driver_suspend()`, `usb_generic_driver_resume()`.
- Global driver object: `struct usb_device_driver usb_generic_driver`.

Dependencies:
- Device-level APIs from usbcore: `usb_set_configuration()`, `usb_notify_add_device()`, `usb_notify_remove_device()`, `usb_port_suspend()/resume()`, `hcd_bus_suspend()/resume()`, `usbfs_notify_*()`.
- Build-time config checks for RNDIS host support.

Integration role:
- Acts as the fallback/default device driver used when no specialized device driver claims the device.
- Device-level probe primarily selects and sets a configuration so interface drivers can then bind to interfaces.

Risks:
- Configuration heuristics are policy-heavy and intentionally imperfect; bad descriptors or unusual config ordering can change binding behavior.
- `use_generic_driver` interacts with deferred reprobe logic from `driver.c`.
- PM behavior differs for root hubs vs non-root devices and USB2 vs USB3 freeze/prethaw handling.

Study notes:
- This file explains why many USB devices “just work” without a dedicated whole-device driver.
- `usb_choose_configuration()` is the main policy function worth studying closely.

## `sources/bpf-next/drivers/usb/core/hcd-pci.c`
Purpose: PCI bus glue for USB host controller drivers (HCDs). Handles PCI resource setup/teardown, IRQ vector allocation, EHCI companion coordination, and PCI PM callbacks.

Important symbols/configuration:
- Companion coordination state: `companions_rwsem`, PCI class filters `CL_UHCI/OHCI/EHCI`.
- Companion iteration helpers: `for_each_companion()` plus callbacks `ehci_pre_add()`, `ehci_post_add()`, `non_ehci_add()`, `ehci_remove()`, `ehci_wait_for_companions()`.
- Probe/remove/shutdown:
  - `usb_hcd_pci_probe()`
  - `usb_hcd_pci_remove()`
  - `usb_hcd_pci_shutdown()`
- PM glue under `CONFIG_PM`:
  - shared helpers `suspend_common()`, `resume_common()`
  - system sleep wrappers and runtime PM wrappers
  - exported `usb_hcd_pci_pm_ops`
- PowerMac-specific ASIC power gating via `powermac_set_asic()` when configured.

Dependencies:
- PCI core: enable/disable, BAR inspection, IRQ vectors, power-state save/restore.
- Generic HCD layer: `usb_create_hcd()`, `usb_add_hcd()`, `usb_remove_hcd()`, `usb_hcd_irq()`, `usb_hc_died()`.
- EHCI companion model depends on `usb_hcd->self.hs_companion` and root-hub configuration control.

Integration role:
- Standard reusable PCI entry layer for HCD drivers, so controller-specific code can focus on `hc_driver` methods.
- Coordinates EHCI takeover of companion controllers during add/resume, avoiding transient root-hub misconfiguration noise.

Risks:
- Companion locking/order matters; `dev_set_drvdata()` is explicitly required under `companions_rwsem`.
- Probe path has many staged resources (PCI enable, IRQ vectors, HCD object, BAR mapping, `usb_add_hcd()`); unwind correctness matters.
- PM assumes root hubs are already suspended before PCI suspend proceeds.

Study notes:
- This file is about bus integration, not USB protocol.
- The EHCI companion handoff logic is the key historical behavior to understand here.

## `sources/bpf-next/drivers/usb/core/hcd.c`
Purpose: core Host Controller Driver framework shared by all USB HCDs. Provides root-hub emulation, URB submission/completion infrastructure, DMA mapping, bus registration, bandwidth accounting, HCD lifecycle, and parts of PM/OTG/test support.

Important symbols/configuration:
- Global HCD/bus state: `usb_bus_idr`, `usb_bus_idr_lock`, `hcd_root_hub_lock`, `hcd_urb_list_lock`, `hcd_urb_unlink_lock`, `usb_kill_urb_queue`.
- Root-hub descriptor tables: `usb31_rh_dev_descriptor`, `usb3_rh_dev_descriptor`, `usb2_rh_dev_descriptor`, `usb11_rh_dev_descriptor`, and config descriptors `fs/hs/ss_rh_config_descriptor`.
- Root-hub request engine:
  - `ascii2desc()`, `rh_string()`
  - `rh_call_control()`, `rh_queue_status()`, `rh_urb_enqueue()`, `usb_rh_urb_dequeue()`
  - polling: `usb_hcd_poll_rh_status()`, `rh_timer_func()`
- Bus/HCD lifecycle:
  - `usb_bus_init()`, `usb_register_bus()`, `usb_deregister_bus()`
  - `__usb_create_hcd()`, `usb_create_hcd()`, `usb_create_shared_hcd()`
  - `usb_add_hcd()`, `usb_remove_hcd()`, `usb_stop_hcd()`
  - refcounting: `usb_get_hcd()`, `usb_put_hcd()`, `hcd_release()`
- URB core:
  - queue bookkeeping: `usb_hcd_link_urb_to_ep()`, `usb_hcd_check_unlink_urb()`, `usb_hcd_unlink_urb_from_ep()`
  - DMA map/unmap: `usb_hcd_map_urb_for_dma()`, `usb_hcd_unmap_urb_for_dma()`, setup helpers, local-memory bounce path
  - submit/unlink/giveback: `usb_hcd_submit_urb()`, `usb_hcd_unlink_urb()`, `usb_hcd_giveback_urb()`, `usb_giveback_urb_bh()`
  - shutdown helpers: `usb_hcd_flush_endpoint()`, `usb_hcd_disable_endpoint()`, `usb_hcd_reset_endpoint()`
- Scheduling/resources: `usb_calc_bus_time()`, `usb_hcd_alloc_bandwidth()`, streams APIs `usb_alloc_streams()/usb_free_streams()`.
- PM/OTG/test-mode extras:
  - bus suspend/resume: `hcd_bus_suspend()`, `hcd_bus_resume()`, `usb_hcd_resume_root_hub()`
  - OTG enumeration kick: `usb_bus_start_enum()`
  - EHSET support under `CONFIG_USB_HCD_TEST_MODE`
- Module param: `authorized_default` drives default device authorization policy in `usb_add_hcd()`.

Dependencies:
- USB device/core layers: hub workqueue, descriptors, usbfs notification, PHY roothub helpers, usbmon, DMA API, workqueues, runtime PM.
- HCD-specific behavior is delegated through `struct hc_driver` callbacks: `start/stop/reset`, `urb_enqueue/dequeue`, `hub_control/status_data`, bandwidth ops, stream ops, PM ops, etc.

Integration role:
- This is the abstraction boundary between generic usbcore and controller-specific HCD implementations.
- It emulates a root hub as a USB device, exposes a `usb_bus`, arbitrates URB lifetime, and normalizes completion semantics across controllers.

Risks:
- Heavy concurrency: root-hub state, URB queues, unlink races, BH giveback queues, shared-HCD peer lifetime.
- DMA mapping correctness is critical; local-memory bounce handling rewrites buffer pointers and depends on transfer flags being balanced.
- Root-hub control handling is synchronous but still routed through generic URB bookkeeping.
- Error unwinding in `usb_add_hcd()` is multi-stage and PHY-aware; missed cleanup would leak bus numbers, IRQs, or root hubs.

Study notes:
- Read in layers: root-hub emulation, URB lifecycle, HCD lifecycle, then PM/support code.
- The exported functions here define most of the contract controller drivers must follow.
- Shared-HCD support and BH giveback behavior are important for modern xHCI-style split controllers and completion-context rules.
