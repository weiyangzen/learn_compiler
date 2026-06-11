# Research: sources/bpf-next/drivers/nvdimm/pmem.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/pmem.c`
- Purpose: main persistent-memory block/DAX driver; handles BIO I/O, poison clearing, dax direct access, disk attachment, and region event handling.
- Important symbols/config: `pmem_submit_bio()`, `__pmem_direct_access()`, `pmem_recovery_write()`, `pmem_attach_disk()`, `nd_pmem_probe()`, `nd_pmem_notify()`, `write_cache` sysfs attr. DAX ops are `direct_access`, `zero_page_range`, `recovery_write`.
- Dependencies/integration: integrates libnvdimm namespaces/regions, PFN metadata from `pfn_devs.c`, badblocks, `dev_pagemap`, block layer, and dax core. Probe tries BTT/PFN/DAX personalities before falling back to raw pmem disk attachment.
- Risks/study notes: poison handling is central: reads fail on bad ranges, writes may attempt `nvdimm_clear_poison()`, and DAX recovery writes serialize page-aligned recovery. `pmem_attach_disk()` has several mutually exclusive mapping modes (`devm_memremap_pages` vs `devm_memremap`), so study how `data_offset` and `pfn_pad` alter visible capacity.
