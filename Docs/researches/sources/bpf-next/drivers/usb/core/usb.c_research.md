# Research: sources/bpf-next/drivers/usb/core/usb.c

Source group: `group-003406-a66a9fd6335f`
Grouped report: `Docs/researches/groups/group-003406-a66a9fd6335f_research.md`

## `sources/bpf-next/drivers/usb/core/usb.c`
Purpose: host-side USB core glue and exported helper library, not a device-specific driver. It owns core init/exit (`usb_init`, `usb_exit`), `struct device_type usb_device_type`, device allocation/lifetime, endpoint/interface lookup helpers, DMA buffer helpers, and some PM/sysfs/debugfs integration.

Important symbols/configuration:
- `nousb` module param gates all USB core bring-up; `usb_disabled()` exports that state.
- `usb_autosuspend_delay` exists only under `CONFIG_PM`; used in `usb_alloc_dev()` to seed runtime PM autosuspend.
- Endpoint helpers: `usb_find_common_endpoints[_reverse]()`, `usb_check_bulk_endpoints()`, `usb_check_int_endpoints()`, `usb_find_alt_setting()`, `usb_ifnum_to_if()`, `usb_altnum_to_altsetting()`.
- Lifetime/refcount helpers: `usb_alloc_dev()`, `usb_get_dev()/usb_put_dev()`, `usb_get_intf()/usb_put_intf()`, `usb_release_dev()`.
- DMA helpers: coherent (`usb_alloc_coherent`, `usb_free_coherent`) via HCD buffer API; noncoherent (`usb_alloc_noncoherent`, `usb_free_noncoherent`) via scatter-gather DMA APIs.
- PM callbacks are wired through `usb_device_pm_ops` into `usb_device_type` when `CONFIG_PM` is enabled.

Dependencies/integration:
- Pulls in bus/class/driver plumbing from the driver core and HCD layer (`usb_bus_type`, `bus_to_hcd`, `usb_register_device_driver`, `usb_hub_init`, `usb_devio_init`, `usb_major_init`).
- Creates/removes sysfs files through callbacks declared in `usb.h`; bus notifier dispatches per-device/per-interface sysfs setup.
- Uses OF/ACPI helpers for topology/device-node assignment, especially in `usb_alloc_dev()`.
- Exports many helpers with `EXPORT_SYMBOL_GPL`, making this file a central ABI surface for other USB drivers.

Risks:
- `usb_find_interface()` calls `put_device(dev)` before returning `to_usb_interface(dev)`; that assumes the caller gets a still-valid pointer after dropping the lookup reference, which is subtle and easy to misuse.
- `usb_alloc_dev()` has complex cleanup/error paths around HCD allocation, topology naming, and OF node selection; topology string overflow is explicitly handled.
- Power-state helpers depend on caller locking/attachment guarantees (`usb_ifnum_to_if`, `usb_lock_device_for_reset` comments matter).
- `__usb_get_extra_descriptor()` only returns `-1`; callers do not get richer parse failure detail.

Study notes:
- This file is the best map of usbcore’s public helper API and object lifetime rules.
- The init/unwind chain in `usb_init()` is a good reference for subsystem ordering and failure rollback discipline.
- `usb_endpoint_max_periodic_payload()` and `usb_endpoint_is_hs_isoc_double()` capture speed-dependent endpoint math that higher layers should not duplicate.
