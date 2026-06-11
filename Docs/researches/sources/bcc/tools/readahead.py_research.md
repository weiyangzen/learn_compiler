# Research: sources/bcc/tools/readahead.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/readahead.py`
Purpose: measures read-ahead efficiency by tracking cache pages allocated during readahead and later consumed via `mark_page_accessed`/`folio_mark_accessed`, reporting unused-page count plus age histogram. Important symbols: maps `flag`, `birth`, `pages`, `dist`; dual BPF templates for kfunc vs kprobe; runtime detection of readahead, cache-allocation, and page/folio access functions. Dependencies/integration: adapts across page/folio kernel evolutions (`__page_cache_alloc`, `filemap_alloc_folio`, `_noprof`, `folio_mark_accessed`); histogram uses age in ms via `bpf_log2l`. Risks/study notes: “in readahead” is tracked per current PID, so nested or unexpected control flow could skew attribution; kernel symbol churn is handled aggressively, but failure to find any supported function exits early by design.
