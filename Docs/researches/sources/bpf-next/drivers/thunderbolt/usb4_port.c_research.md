# Research: sources/bpf-next/drivers/thunderbolt/usb4_port.c

Source group: `group-003372-22407aa47cf3`
Grouped report: `Docs/researches/groups/group-003372-22407aa47cf3_research.md`

## `sources/bpf-next/drivers/thunderbolt/usb4_port.c`
Purpose: exposes each USB4 port as a Linux device with sysfs controls and connector-component binding, mainly for link-type reporting and retimer offline/rescan service operations.

Important symbols/configuration: `connector_ops` creates bidirectional sysfs links between the USB4 port device and an external connector device; `link_show` reports `usb4`, `tbt`, or `none` based on upstream/remote/XDomain link state; `offline` and `rescan` sysfs attributes drive retimer access workflows through `usb4_port_offline()`, `usb4_port_online()`, and `tb_retimer_scan()`; `service_attr_is_visible()` hides offline/rescan unless `usb4->can_offline` is set.

Dependencies: relies on `tb.h` types, runtime PM, component framework, firmware-node helpers, and the router-offline/retimer helpers implemented in `usb4.c`. `usb4_usb3_port_match()` also ties USB3 firmware descriptions to USB4 port indices via `usb4_port_index()`.

Integration role: created per null/USB4-capable port by `usb4_switch_add_ports()` in `usb4.c`; gives userspace a device model anchor for wakeup policy, connector relationships, and offline retimer maintenance.

Risks: offline mode only works for disconnected ports and requires platform ACPI support to power retimers; `pm_runtime_get_sync()` return values are not checked before proceeding; `usb4_port_device_resume()` re-enters offline mode after system resume, so resume correctness depends on lower-level retimer/offline helpers being idempotent.

Study notes: read together with `usb4_switch_add_ports()/remove_ports()` and retimer sideband functions. The sysfs ABI here is small but operationally important.
