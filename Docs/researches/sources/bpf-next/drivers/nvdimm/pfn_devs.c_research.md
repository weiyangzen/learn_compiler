# Research: sources/bpf-next/drivers/nvdimm/pfn_devs.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/pfn_devs.c`
- Purpose: manages `nd_pfn` devices, sysfs attributes, PFN superblock validation/initialization, and `dev_pagemap` setup for fsdax/ram-like namespaces.
- Important symbols/config: sysfs attrs `mode`, `align`, `uuid`, `namespace`, `resource`, `size`, `supported_alignments`; constructors `nd_pfn_create()`, `nd_pfn_probe()`, validator `nd_pfn_validate()`, initializer `nd_pfn_init()`, exported `nvdimm_setup_pfn()`.
- Dependencies/integration: depends on `pfn.h`, namespace I/O helpers, badblocks handling, `devm_namespace_enable/disable()`, `memremap_compat_align()`, and region seeds from the libnvdimm core. It is the bridge from namespace metadata to live fsdax page mapping geometry.
- Risks/study notes: validation is strict on signature, checksum, parent UUID, alignment, page size, and resource boundaries; mismatches often return `-EOPNOTSUPP` rather than silently adapting. Metadata clearing for PFN_MODE_PMEM temporarily re-enables the namespace and writes zero pages over badblock-covered memmap space.
