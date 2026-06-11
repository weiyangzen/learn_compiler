# Research: sources/bpf-next/drivers/cxl/core/core.h

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/cxl/core/core.h`
Internal umbrella header for CXL core, declaring region/DPA/mailbox/RAS/feature helpers, exported device types and attributes, lock domains (`struct cxl_rwsem`), and host-resolution helpers like `port_to_host()` / `dport_to_host()`. Its integration role is to define the compile-time contract across `drivers/cxl/core` and the higher-level ACPI/PCI drivers, with large `#ifdef CONFIG_CXL_*` stub sections preserving linkability when subsystems are disabled. Study note: many APIs only exist conditionally, so call sites must be read together with the relevant Kconfig path to understand whether behavior is real or a no-op stub.
