# Research: sources/bcc/libbpf-tools/cachestat.c

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/cachestat.c`
- Purpose/role: chooses the appropriate attach points for cache accounting, loads the BPF object, periodically atomically drains BSS counters, and combines them with `/proc/meminfo`.
- Key points: it dynamically resolves `account_page_dirtied` vs `folio_account_dirtied` vs writeback tracepoints, and requires BPF map memory-mapping (`obj->bss`) to read/reset counters in place. Risks/study notes: hit ratio is reconstructed heuristically (`hits = total - misses` with clamping), so userspace math is part of tool semantics, not just presentation.
