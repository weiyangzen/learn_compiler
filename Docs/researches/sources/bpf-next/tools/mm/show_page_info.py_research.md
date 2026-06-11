# Research: sources/bpf-next/tools/mm/show_page_info.py

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/mm/show_page_info.py`
`drgn` script that prints detailed page state for a PID and virtual address. Important functions: `format_page_data()` raw hex dump of `struct page`, `get_memcg_info()` decoding `memcg_data`/objcg/slabobj_ext tagging, and `show_page_state()` which reports PFN/phys/virt/refcount/mapcount/index/mapping/VMA plus compound/slab classification. Dependencies: `drgn`, `drgn.helpers.linux.*`, kernel symbols/constants exposed through the live kernel debug context. Risks/study notes: tightly coupled to current kernel internal layout (`memcg_data`, `__folio_index`, compound helpers), error handling is best-effort, and the script assumes a global `prog` object provided by drgn.
