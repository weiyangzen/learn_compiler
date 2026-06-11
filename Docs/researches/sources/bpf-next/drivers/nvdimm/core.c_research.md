# Research: sources/bpf-next/drivers/nvdimm/core.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/core.c`
- Holds shared core infrastructure: bus-global lists/locks, shared memory-map caching for provider resources, common UUID/size sysfs helpers, bus-level sysfs attributes, firmware activation plumbing, and module init/exit sequencing.
- Key symbols are `nvdimm_bus_lock/unlock`, `devm_nvdimm_memremap`, `nd_fletcher64`, `nd_uuid_store`, `nd_size_select_{show,store}`, and `libnvdimm_init/exit`. Dependencies include the bus type from `bus.c`, mapping reuse via `struct nvdimm_map`, and provider firmware ops.
- Integration role is cross-cutting utility and subsystem bootstrap. Study notes: `devm_nvdimm_memremap` deduplicates mappings by physical offset under the bus lock, `nd_fletcher64` underpins both BTT and label checksum validation, and firmware sysfs visibility is capability-gated at runtime.
