# Research: sources/bpf-next/drivers/usb/core/hcd.c

Source group: `group-003403-6ad31000e2bc`
Grouped report: `Docs/researches/groups/group-003403-6ad31000e2bc_research.md`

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
