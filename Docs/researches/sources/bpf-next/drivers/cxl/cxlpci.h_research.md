# Research: sources/bpf-next/drivers/cxl/cxlpci.h

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/cxlpci.h`
- PCI-specific CXL header: defines register block types, CDAT DOE response layouts, restricted-CXL helpers, RAS hooks, and PCI register setup entry points.
- Important symbols: `enum cxl_regloc_type`, CDAT response structs (`cdat_header`, `cdat_entry_header`, `cdat_doe_rsp`), `cxl_pci_flit_256()`, `is_cxl_restricted()`, and `cxl_pci_setup_regs()`.
- Integration role: bridges generic CXL core code to PCI enumeration and PCIe capabilities; `pci.c` and `port.c` use it for register discovery, RCH detection, CDAT handling, and optional RAS integration.
- Risks / study notes: `is_cxl_restricted()` relies on PCIe type alone; DOE/CDAT parsing is only declared here, not validated. Config-gated RAS stubs mean callers must tolerate no-op behavior.
