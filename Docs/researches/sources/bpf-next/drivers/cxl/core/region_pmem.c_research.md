# Research: sources/bpf-next/drivers/cxl/core/region_pmem.c

Source group: `group-001254-176b1ceb718d`
Grouped report: `Docs/researches/groups/group-001254-176b1ceb718d_research.md`

## `sources/bpf-next/drivers/cxl/core/region_pmem.c`
- Purpose: creates the `cxl_pmem_region` bridge between a committed PMEM-mode CXL region and the NVDIMM/bridge side of the stack.
- Important symbols/configuration: `cxl_pmem_region_type`, `is_cxl_pmem_region()`, `to_cxl_pmem_region()`, `cxl_pmem_region_alloc()`, and `devm_cxl_add_pmem_region()`.
- Dependencies: committed region state and target list from `region.c`, memdev endpoint decoders, and NVDIMM bridge lookup via `cxl_find_nvdimm_bridge()`.
- Integration role: snapshots per-target DPA mappings into `mapping[]`, pins each `cxl_memdev`, and registers a `pmem_region%d` child device tied to a `cxl_nvdimm_bridge`.
- Risks: lifetime is carefully synchronized with the bridge device lock and devm actions; bridge absence or bridge driver teardown aborts registration; mapping snapshot is taken under region read lock and assumes region config stability after commit.
- Study notes: the two cleanup helpers, `cxlr_pmem_unregister()` and `cxlr_release_nvdimm()`, are key to understanding how region and bridge lifetimes stay consistent.
