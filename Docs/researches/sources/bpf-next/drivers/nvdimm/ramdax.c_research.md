# Research: sources/bpf-next/drivers/nvdimm/ramdax.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/ramdax.c`
- Purpose: synthetic NVDIMM/libnvdimm backend for RAM-backed persistent-memory resources, including label emulation and region creation.
- Important symbols/config: `LABEL_AREA_SIZE`, `struct ramdax_dimm`, `ramdax_register_dimm()`, `ramdax_register_region()`, `ramdax_ctl()` with `ND_CMD_GET_CONFIG_SIZE/GET_CONFIG_DATA/SET_CONFIG_DATA`.
- Dependencies/integration: registers an `nvdimm_bus`, creates `nvdimm` objects with labeling support, exposes label area via memremapped tail of each resource, and creates pmem regions over the remaining capacity.
- Risks/study notes: resource capacity is reduced by `LABEL_AREA_SIZE`; config-data bounds checks use `size_add()`/`struct_size()`. Error handling in `ramdax_probe_of()` notes a FIXME: already-registered DIMMs are not unwound on later failure.
