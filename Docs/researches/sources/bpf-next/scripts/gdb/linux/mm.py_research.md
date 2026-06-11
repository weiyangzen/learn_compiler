# Research: sources/bpf-next/scripts/gdb/linux/mm.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/mm.py`
Large architecture-specific memory helper module for x86_64 and arm64. It defines the `page_ops` selector, backend classes with PFN/page/virt/phys conversion logic, sparsemem section validation, KASAN tag handling, and user commands like `lx-pfn_to_page`, `lx-virt_to_phys`, and `lx-pfn_to_kaddr`. Dependencies are extensive: generated config constants, live kernel symbols/registers, and exact `struct mem_section`/`struct page` layouts. Risks are strong config/arch assumptions (`CONFIG_SPARSEMEM_VMEMMAP` only, x86_64/aarch64 only) and duplicated hard-coded address-space formulas that must stay aligned with kernel MM internals.
