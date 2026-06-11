# Research: sources/bpf-next/include/linux/device.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/device.h`
- Purpose: central driver-core header defining `struct device` and generic device-model APIs.
- Important symbols/config: `struct device`, `struct device_type`, attribute helper macros (`DEVICE_ATTR_*`), device links/types/location/removability enums, driver override helpers, registration/add/remove APIs, locking helpers/guards, firmware-node helpers, device creation helpers, and supplier/consumer link APIs.
- Dependencies/integration: this is the hub for the Linux driver model; it pulls in bus/class/devres/driver subheaders, PM, DMA, firmware nodes, IOMMU, MSI, sysfs, and energy model support.
- Risks/study notes: `struct device` is extremely broad and config-sensitive; many members exist only under specific configs, but layout is still public to in-kernel users. The driver override API is lock-protected and should be used instead of touching fields directly. Device lifecycle is reference-counted and release-callback-driven; misuse commonly causes leaks or use-after-free.
