# Research: sources/bpf-next/fs/coda/coda_cache.h

Source group: `group-003556-0ad05c521fd9`
Grouped report: `Docs/researches/groups/group-003556-0ad05c521fd9_research.md`

## `sources/bpf-next/fs/coda/coda_cache.h`
Purpose: declarations for Coda permission-cache and child-invalidation helpers.
Key symbols: `coda_cache_enter`, `coda_cache_clear_inode`, `coda_cache_clear_all`, `coda_cache_check`, `coda_flag_inode_children`.
Dependencies/integration: shared header for `cache.c` consumers.
Risks/study notes: minimal surface area; behavior details live in `cache.c`.
