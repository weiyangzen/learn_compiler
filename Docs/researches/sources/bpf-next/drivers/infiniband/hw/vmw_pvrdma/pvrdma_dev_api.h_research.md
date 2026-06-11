# Research: sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_dev_api.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/vmw_pvrdma/pvrdma_dev_api.h`
Purpose: device-facing ABI and hardware contract definitions for PVRDMA. It contains register offsets, capability/version macros, command/response structures, event structures, shared-region layout, and page-directory format.

Important symbols: `PVRDMA_VERSION`, `PVRDMA_SUPPORTED()`, `struct pvrdma_device_shared_region`, `struct pvrdma_device_caps`, `enum pvrdma_device_ctl`, command enums, and `union pvrdma_cmd_req/resp`. `#pragma pack(push, 1)` on the shared region makes layout stability explicit.

Dependencies/integration: included by the private header and consumed throughout the driver for MMIO, firmware negotiation, and command marshaling. This is the closest thing here to a device ABI definition.

Risks/study notes: version/capability checks are narrow and encode specific supported transitions, especially around RoCE v1/v2 and 64-bit UAR PFNs. Because the command structs are shared-memory ABI, field ordering and packing are critical.
