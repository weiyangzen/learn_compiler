# Research: sources/bpf-next/drivers/dax/cxl.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/cxl.c`
- DAX backend that exposes CXL RAM regions as devdax devices.
- Important symbols: `cxl_dax_region_probe()`, `cxl_dax_region_driver`, deferred registration work, and `MODULE_ALIAS_CXL(CXL_DEVICE_DAX_REGION)`.
- Integration role: binds to CXL DAX-region devices created by the CXL subsystem, allocates a DAX region over the CXL HPA range, and creates a devdax instance with `memmap_on_memory = true`.
- Risks / study notes: deferred registration exists specifically to avoid racing `dax_hmem`; this file is mostly about ownership arbitration between CXL-native and HMEM fallback DAX paths.
