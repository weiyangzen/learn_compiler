# Research: sources/bpf-next/drivers/cdx/cdx.h

Source group: `group-001081-23f76bf31dbd`
Grouped report: `Docs/researches/groups/group-001081-23f76bf31dbd_research.md`

## `sources/bpf-next/drivers/cdx/cdx.h`
- Purpose: internal CDX core header shared with controller code.
- Important symbols: `struct cdx_dev_params` carries firmware-enumerated identity, resource, requester-ID, MSI, and parent linkage data; declarations for `cdx_register_controller()`, `cdx_unregister_controller()`, `cdx_device_add()`, `cdx_bus_add()`, and `cdx_msi_domain_init()`.
- Dependencies: public CDX bus header `linux/cdx/cdx_bus.h`.
- Integration role: forms the contract between controller-side enumeration logic and the generic CDX bus core.
- Risks: `res` is fixed at `MAX_CDX_DEV_RESOURCES`; callers must fully populate fields before `cdx_device_add()`.
- Study notes: compare this private creation struct with runtime `struct cdx_device` in the public header to see which fields are controller-supplied vs bus-managed.
