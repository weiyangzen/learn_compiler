# Research: sources/bpf-next/drivers/nvdimm/nd-core.h

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/nd-core.h`
- Internal core header for libnvdimm shared objects and APIs: defines `struct nvdimm_bus`, `struct nvdimm`, shared global declarations, and many cross-file helper prototypes.
- Important configuration points are the private `nvdimm_bus` fields (`probe_active`, `ioctl_active`, `mapping_list`, `reconfig_mutex`, `badrange`) and `nvdimm` state (`cmd_mask`, `busy`, security/fw ops). It also provides compile-time stubs when `CONFIG_ND_CLAIM` is disabled.
- Integration role is internal coupling glue. Study notes: many higher-level behaviors depend on these hidden private layouts, especially bus reconfiguration locking and security flag interpretation, so this header is the best map of subsystem-wide control objects.
