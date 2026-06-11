# Research: sources/bpf-next/drivers/cxl/core/pmem.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/pmem.c`
- Provides the core bridge objects that connect CXL topology to LIBNVDIMM concepts: a root-relative `cxl_nvdimm_bridge` and per-memdev `cxl_nvdimm` devices.
- Important symbols are the device types `cxl_nvdimm_bridge_type` and `cxl_nvdimm_type`, the discovery helper `cxl_find_nvdimm_bridge()`, and the creation paths `__devm_cxl_add_nvdimm_bridge()` / `devm_cxl_add_nvdimm()`.
- Integration role: a root CXL port can host an NVDIMM bridge if PMEM support is enabled, and each `cxl_memdev` can then be bound under that bridge as a `pmem%d` child once the bridge driver has registered an `nvdimm_bus`.
- Risks/study notes: attach success is validated by checking that a driver bound to the new device, so failure can reflect either absence of PMEM support or a race with teardown; `devm_cxl_add_nvdimm()` intentionally takes both the root `uport_dev` lock and the bridge device lock before trusting `nvdimm_bus`.
