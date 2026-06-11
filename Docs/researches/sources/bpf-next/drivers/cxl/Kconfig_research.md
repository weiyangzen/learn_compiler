# Research: sources/bpf-next/drivers/cxl/Kconfig

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/cxl/Kconfig`
Defines the CXL subsystem menu and a dense set of feature toggles for PCI manageability, ACPI discovery, memory expansion, PMEM bridging, feature mailboxes, EDAC controls, region support, suspend, RAS, and AMD ATL translation support. The integration role is top-level feature composition: `CXL_BUS` selects firmware/resource infrastructure and subordinate options decide which core and endpoint drivers build. Study note: several features are `default CXL_BUS`, so enabling the bus pulls in a broad baseline unless explicitly disabled.
