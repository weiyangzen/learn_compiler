# Research: sources/bpf-next/tools/testing/nvdimm/pmem-dax.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/pmem-dax.c`
- Purpose: test-specific `__pmem_direct_access()` implementation that adapts PMEM DAX access to vmalloc-backed test resources and badblock injection.
- Important symbols: `__pmem_direct_access(struct pmem_device *, pgoff_t, long, enum dax_access_mode, void **, unsigned long *)`.
- Dependencies: `test/nfit_test.h`, `<pmem.h>`, `<nd.h>`, `is_bad_pmem()`, `get_nfit_res()`, `vmalloc_to_page()`.
- Integration role: substitutes for normal PMEM direct-access logic in the test-linked module so filesystem/DAX paths can still obtain PFNs and virtual addresses.
- Risks: intentionally limits test DAX to one page at a time for vmalloc-backed resources; mixes physical and vmalloc-derived PFNs depending on backing type.
- Study notes: compare with `dax-dev.c`; both solve the same “synthetic memory is not real physical memory” problem at different layers.
