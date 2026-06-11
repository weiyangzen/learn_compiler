# Research: sources/bpf-next/scripts/gdb/linux/page_owner.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/page_owner.py`
Page-owner inspection utilities for systems built with `CONFIG_PAGE_OWNER`. Key logic is `lookup_page_ext()`, `get_page_owner()`, `read_page_owner_by_addr()`, and the full-memory scan in `read_page_owner()`, with optional stack traces delegated to `stackdepot`. It depends on `mm.page_ops`, page-ext metadata, generated flags, and `page_owner_ops["offset"]`. Risks are performance and validity: whole-PFN scans can be expensive, and correctness depends on page-ext layout and the page-owner subsystem being initialized.
