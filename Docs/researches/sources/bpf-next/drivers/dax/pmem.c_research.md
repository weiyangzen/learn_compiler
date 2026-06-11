# Research: sources/bpf-next/drivers/dax/pmem.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/pmem.c`
- DAX frontend for libnvdimm PMEM namespaces configured in device-dax mode.
- Important symbols: `__dax_pmem_probe()`, parsing of `struct nd_pfn_sb`, reservation of namespace metadata area, `alloc_dax_region()` with `IORESOURCE_DAX_STATIC`, and `devm_create_dev_dax()`.
- Dependencies / integration: sits on libnvdimm ND devices, not CXL directly. It converts an nd_pfn namespace into a static DAX region backed by a supplied `dev_pagemap`.
- Risks / study notes: correctness depends on `nd_pfn` metadata parsing and the namespace name format `namespace%d.%d`. Static-region assumptions differ from dynamic DAX paths.
