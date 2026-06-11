# Research: sources/bpf-next/include/xen/interface/grant_table.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/grant_table.h`
Purpose: public ABI for cross-domain page sharing, mapping, copying, and ownership transfer. Key symbols are `grant_entry_v1`, `grant_entry_header`, `grant_entry_v2`, `GTF_*` entry/flag bits, `GNTTABOP_*` hypercall opcodes, `gnttab_*` request structs, `GNTMAP_*` mapping flags, and `GNTST_*` status codes; it depends on `xen/interface/xen.h` for `domid_t`, `xen_pfn_t`, and guest-handle macros, and it underpins higher-level PV I/O protocols that exchange ring/data pages by grant ref. Risks/study notes: the header documents required memory-ordering and `cmpxchg` rules for safe entry lifecycle, version 1 vs 2 layout differences are ABI-relevant, version 2 splits status into separate frames for synchronization, and transitive/sub-page/full-page grants have distinct semantics that consumers must not mix.
