# Research: sources/bpf-next/drivers/cdx/controller/cdx_controller.c

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/controller/cdx_controller.c`
- Purpose: platform controller driver for `"xlnx,versal-net-cdx"` that ties firmware MCDI, rpmsg transport, MSI domain creation, and CDX bus scanning together.
- Important symbols: controller ops `cdx_ops`, scan routine `cdx_scan_devices()`, firmware-backed config dispatcher `cdx_configure_device()`, rpmsg lifecycle hooks `cdx_rpmsg_post_probe()` / `cdx_rpmsg_pre_remove()`, probe/remove `xlnx_cdx_probe()` / `xlnx_cdx_remove()`.
- Dependencies: platform bus, OF matching, controller-private MCDI APIs (`cdx_mcdi_*`), generic CDX core (`cdx_register_controller()`, `cdx_bus_add()`, `cdx_device_add()`), MSI domain helper.
- Integration role: after rpmsg becomes available, it registers a `struct cdx_controller`; enumeration loops over firmware-reported buses and devices and materializes them on the Linux CDX bus.
- Risks: probe treats missing MSI domain as fatal even when `CONFIG_GENERIC_MSI_IRQ` is enabled but hardware/DT support may be absent; scan continues on per-bus/per-device errors, so partial enumeration is expected; cleanup relies on rpmsg pre-remove to unregister the controller.
- Study notes: the core controller-to-bus handshake is `xlnx_cdx_probe()` -> `cdx_setup_rpmsg()` -> async rpmsg probe work -> `cdx_register_controller()` -> `ops->scan()`.
