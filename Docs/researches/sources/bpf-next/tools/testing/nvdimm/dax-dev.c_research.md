# Research: sources/bpf-next/tools/testing/nvdimm/dax-dev.c

Source group: `group-004572-1041eb3f8ad3`
Grouped report: `Docs/researches/groups/group-004572-1041eb3f8ad3_research.md`

## `sources/bpf-next/tools/testing/nvdimm/dax-dev.c`
- Purpose: test-specific `dax_pgoff_to_phys()` implementation for device-dax when backing memory may be vmalloc-based test memory.
- Important symbols: `dax_pgoff_to_phys(struct dev_dax *, pgoff_t, unsigned long)`.
- Dependencies: `test/nfit_test.h`, `drivers/dax/dax-private.h`, `get_nfit_res()`, `vmalloc_to_page()`, `page_to_pfn()`.
- Integration role: translates DAX offsets to physical addresses while falling back to page-backed translation for nfit test resources that are not truly linear physical memory.
- Risks: returns `-1` cast as `phys_addr_t` for failure; only supports vmalloc-backed resources when `region->align <= PAGE_SIZE`.
- Study notes: this is one of the key ABI-bridging shims that lets real DAX code operate on synthetic memory.
