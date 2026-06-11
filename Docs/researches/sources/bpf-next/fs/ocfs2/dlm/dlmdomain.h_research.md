# Research: sources/bpf-next/fs/ocfs2/dlm/dlmdomain.h

Source group: `group-003641-b2288311bf4f`
Grouped report: `Docs/researches/groups/group-003641-b2288311bf4f_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmdomain.h`
- Purpose: small public domain-state helpers and exports for the global domain registry.
- Important symbols:
  - `extern spinlock_t dlm_domain_lock;`
  - `extern struct list_head dlm_domains;`
  - Inline predicates `dlm_joined()` and `dlm_shutting_down()`.
  - `dlm_fire_domain_eviction_callbacks()`.
- Dependencies/configuration: depends on `struct dlm_ctxt` state values being defined in shared DLM headers.
- Integration role: lightweight API used by other DLM components to query domain state without open-coding lock acquisition.
- Risks: the helpers only test one state each; callers needing broader “usable domain” semantics must use the appropriate function elsewhere, not these inlines.
- Study notes: `dlm_domain_fully_joined()` in `dlmdomain.c` is intentionally broader than `dlm_joined()`.
