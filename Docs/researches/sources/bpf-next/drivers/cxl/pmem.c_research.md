# Research: sources/bpf-next/drivers/cxl/pmem.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/pmem.c`
- PMEM/NVDIMM integration layer for CXL. It registers CXL NVDIMM bridge devices, exposes NVDIMM command handling over the CXL mailbox, and creates libnvdimm PMEM regions from CXL regions.
- Important symbols: `devm_cxl_add_nvdimm_bridge()`, `cxl_nvdimm_probe()`, `cxl_pmem_nvdimm_ctl()`, LSA mailbox helpers, `cxl_pmem_region_probe()`, and the three `cxl_driver` instances for bridge, nvdimm, and pmem region.
- Integration role: connects CXL memdevs with libnvdimm by translating mailbox commands into `ND_CMD_*` operations and converting CXL region mappings into `nd_region` descriptors with interleave cookies.
- Risks / study notes: `exclusive_cmds` prevents mailbox conflicts but only for listed commands. PMEM region creation assumes valid per-device serials for cookie generation. Dirty-shutdown tracking is opportunistic and hidden if unsupported. Resource insertion into `iomem_resource` is ABI-visible and failure-prone.
