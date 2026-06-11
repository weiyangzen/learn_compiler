# Research: sources/bpf-next/include/trace/events/filemap.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/filemap.h`
- Purpose: MM/VFS tracepoints around page-cache insertion/removal, filemap page range lookup/mapping, page faults, and writeback error sequence propagation.
- Important symbols/config: event classes `mm_filemap_op_page_cache` and `_range`; standalone events `mm_filemap_fault`, `filemap_set_wb_err`, `file_check_and_advance_wb_err`; fields focus on inode, device, folio PFN/order, offsets, and `errseq_t`.
- Dependencies/integration: uses `folio`, `address_space`, `file`, `errseq_t`, and VFS inode/superblock or `i_rdev` fallback when no superblock exists. These events bridge MM page-cache operations with filesystem identity.
- Risks/study notes: device selection intentionally falls back to `i_rdev`; offsets are reported in bytes from page indices; tracing writeback errors is ABI-relevant for debugging fsync semantics. Study together with `errseq` propagation rules and folio order handling.
