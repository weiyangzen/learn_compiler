# Research: sources/bpf-next/drivers/nvdimm/namespace_devs.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/namespace_devs.c`
- Implements namespace device creation/probing, sysfs for namespace size/UUID/mode/holder metadata, PMEM DPA allocation growth/shrink logic, label scanning, and registration of namespace devices per region.
- Important symbols are `nd_region_register_namespaces`, `create_namespace_pmem`, `scan_labels`, `__size_store`, `namespace_update_uuid`, `nd_namespace_label_update`, and DPA allocation helpers (`scan_allocate`, `grow_dpa_allocation`, `shrink_dpa_allocation`). Dependencies include DIMM label state, DPA resource trees, claim-class helpers, and region geometry/alignment.
- Integration role is the namespace provisioning control plane between raw region mappings and claim personalities. Risks/study points are the nontrivial DPA allocator rules for contiguous PMEM extents, label-driven reconstruction of namespaces across mappings, and the fact that UUID rename is blocked once labels exist to avoid losing track of previous allocations.
