# Research: sources/bpf-next/drivers/nvdimm/of_pmem.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvdimm/of_pmem.c`
- Purpose: device-tree frontend for registering `pmem-region` resources as libnvdimm buses and regions.
- Important symbols/config: `of_pmem_region_probe()`, `of_pmem_region_remove()`, compatible strings `"pmem-region"` and `"pmem-region-v2"`, optional DT boolean `"volatile"`.
- Dependencies/integration: allocates `struct of_pmem_private`, registers an `nvdimm_bus`, then creates either volatile or persistent regions from `pdev->resource[]`; sets `ND_REGION_PAGEMAP`, and for persistent regions also `ND_REGION_PERSIST_MEMCTRL`.
- Risks/study notes: partial region creation failures are only warned, not rolled back; bus stays registered even if some resources fail. Study the split between volatile vs persistent region creation and how DT resource layout drives region topology.
