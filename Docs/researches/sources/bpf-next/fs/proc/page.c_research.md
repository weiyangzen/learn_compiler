# Research: sources/bpf-next/fs/proc/page.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/page.c`
- Purpose: implements physical-page monitoring files such as `/proc/kpagecount`, `/proc/kpageflags`, and optional `/proc/kpagecgroup`.
- Important symbols/config: `kpage_read()`, `stable_page_flags()`, `kpagecount_proc_ops`, `kpageflags_proc_ops`, optional `kpagecgroup_proc_ops`. `get_max_dump_pfn()` uses `CONFIG_SPARSEMEM`; cgroup file is gated by `CONFIG_MEMCG`.
- Dependencies/integration: depends on page snapshot helpers, folio mapcount helpers from `internal.h`, MM/page-flag APIs, and `mem_lseek`.
- Risks/study notes: exported data is ABI-like and heavily bit-encoded. `stable_page_flags()` intentionally synthesizes user-visible flags rather than exposing raw kernel bits; maintaining bit meanings is compatibility-sensitive.
