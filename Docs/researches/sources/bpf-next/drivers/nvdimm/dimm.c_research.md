# Research: sources/bpf-next/drivers/nvdimm/dimm.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/dimm.c`
- Defines the active DIMM driver probe/remove path that initializes security state, namespace label area state, cached DPA allocations, and driver-private `nvdimm_drvdata`.
- Important symbols are `nvdimm_probe`, `nvdimm_remove`, and the `nvdimm_driver` registration. Dependencies include security helpers, config-data reads, label parsing (`nvdimm_init_nsarea`, `nd_label_data_init`, `nd_label_reserve_dpa`), and bus locking.
- Integration role is enabling per-DIMM metadata before regions/namespaces can be safely interpreted. Risks/study points are the nuanced `-EACCES` handling that marks DIMMs locked instead of hard-failing in some stages, and the fact that label reservation happens under the bus lock and influences later namespace allocation accounting.
