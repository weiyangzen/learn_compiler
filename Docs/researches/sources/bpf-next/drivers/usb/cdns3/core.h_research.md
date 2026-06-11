# Research: sources/bpf-next/drivers/usb/cdns3/core.h

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/cdns3/core.h`
- Purpose: shared public header for Cadence DRD core state, role-driver abstraction, platform quirks, controller version constants, and exported lifecycle APIs.
- Important symbols: `struct cdns_role_driver`, `struct cdns3_platform_data`, `struct cdns`; version tags `CDNS3_CONTROLLER_V0/V1` and `CDNSP_CONTROLLER_V2`; PM wrappers for `cdns_suspend()/resume()`.
- Dependencies/integration: anchors the entire `cdns3` subtree; host, gadget, and DRD code all populate `struct cdns.roles[]`, PHY pointers, IRQs, register mappings, and `gadget_init`.
- Risks/study notes: the role array is indexed by `enum usb_role`, so callers must keep `USB_ROLE_NONE/HOST/DEVICE` alignment intact. The comment notes a mutex “used in workqueue”, which matches role-switch serialization and is worth following when studying concurrency.
