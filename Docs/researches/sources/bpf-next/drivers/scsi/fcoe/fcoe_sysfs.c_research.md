# Research: sources/bpf-next/drivers/scsi/fcoe/fcoe_sysfs.c

Source group: `group-003201-844aa65d2042`
Grouped report: `Docs/researches/groups/group-003201-844aa65d2042_research.md`

## `sources/bpf-next/drivers/scsi/fcoe/fcoe_sysfs.c`
- Purpose: sysfs and bus-layer plumbing for FCoE controllers (`fcoe_ctlr_device`) and discovered FCFs (`fcoe_fcf_device`), including attributes, controller/FCF object lifetime, and delayed dev-loss handling.
- Important symbols/configuration: module param `fcf_dev_loss_tmo`; generated device attributes for controller mode/enabled/FIP VLAN responder/LESB/timers and FCF identity/state/priority/VLAN; `fcoe_bus_type`; object constructors/destructors `fcoe_ctlr_device_add()`, `fcoe_ctlr_device_delete()`, `fcoe_fcf_device_add()`, `fcoe_fcf_device_delete()`.
- Dependencies/integration: used by the FCoE transport and controller layers to expose runtime objects to sysfs. It depends on callback template members in `struct fcoe_sysfs_function_template` for driver-specific reads/writes and on bus-wide store handlers `fcoe_ctlr_create_store()` / `fcoe_ctlr_destroy_store()` from `fcoe_transport.c`.
- Lifecycle notes: controller objects own ordered workqueues for immediate work and delayed devloss work. FCF deletion is two-phase: mark disconnected and queue delayed removal, then unregister the device in `fcoe_fcf_device_final_delete()`.
- Risks/study notes: `store_ctlr_enabled()` mutates `ctlr->enabled` before calling the driver callback, so callback failure leaves the visible state changed. Attr-generation macros compress a lot of behavior; when studying a sysfs field, check whether it uses a callback-backed getter or direct private state. Object lifetime is device-model-driven, so workqueue flush order and `device_unregister()` timing matter.
