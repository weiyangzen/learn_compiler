# Research: sources/bpf-next/drivers/nvdimm/pfn.h

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/pfn.h`
- Purpose: on-media superblock definition for PFN/DAX namespaces.
- Important symbols/config: `PFN_SIG`, `DAX_SIG`, `struct nd_pfn_sb`; versioned fields include `dataoff`, `npfns`, `mode`, legacy `start_pad`, `end_trunc`, `align`, `page_size`, `page_struct_size`, `checksum`.
- Dependencies/integration: consumed by PFN/DAX setup and validation in `pfn_devs.c`; field layout is ABI-relevant because it is persisted on the namespace at fixed offset.
- Risks/study notes: comments explicitly mark `start_pad` as deprecated and explain legacy dax breakage; version-minor gates in readers are essential for backward compatibility.
