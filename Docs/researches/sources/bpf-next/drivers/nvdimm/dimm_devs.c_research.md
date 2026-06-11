# Research: sources/bpf-next/drivers/nvdimm/dimm_devs.c

Source group: `group-002930-66481af8ca0f`
Grouped report: `Docs/researches/groups/group-002930-66481af8ca0f_research.md`

## `sources/bpf-next/drivers/nvdimm/dimm_devs.c`
- Implements DIMM device creation, sysfs attributes, config-data transfer helpers, security/firmware sysfs, DPA resource accounting, and provider-facing convenience APIs.
- Key symbols include `nvdimm_get_config_data`, `nvdimm_set_config_data`, `__nvdimm_create`, `nvdimm_delete`, `nvdimm_allocate_dpa`, `nvdimm_allocated_dpa`, `nd_pmem_available_dpa`, and `nd_pmem_max_contiguous_dpa`. Dependencies span provider `ndctl` commands, security ops, firmware ops, and region alignment data.
- Integration role is large: this file is the DIMM control plane and the backing allocator for namespace label-driven DPA reservations. Study notes: DPA resources are tracked as named `struct resource`s keyed by namespace UUID strings, alignment rules are enforced per interleave-way, and many sysfs knobs are visibility-gated by detected capabilities/security state.
