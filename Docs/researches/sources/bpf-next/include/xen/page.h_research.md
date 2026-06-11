# Research: sources/bpf-next/include/xen/page.h

Source group: `group-003892-3358877d4ab9`
Grouped report: `Docs/researches/groups/group-003892-3358877d4ab9_research.md`

## `sources/bpf-next/include/xen/page.h`
- Purpose: Linux Xen page-size and PFN/page conversion helpers.
- Important symbols: `XEN_PAGE_SHIFT/SIZE/MASK`, `xen_pfn_to_page`, `page_to_xen_pfn`, `XEN_PFN_PER_PAGE`, `XEN_PFN_DOWN/UP`, `xen_page_to_gfn`, `struct xen_memory_region`, globals `xen_extra_mem` and `xen_released_pages`.
- Dependencies/integration: bridges Linux `PAGE_SIZE` world with Xen’s fixed 4 KiB hypercall page unit; includes arch Xen page helpers.
- Risks: comments explicitly assume `PAGE_SIZE` is a multiple of `XEN_PAGE_SIZE`; conversions rely on shift arithmetic and would misbehave if that assumption changed.
- Study notes: this header is foundational for any code translating between Linux page units and Xen PFNs/GFNs.
