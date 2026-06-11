# Research: sources/bpf-next/mm/hwpoison-inject.c

Source group: `group-004001-f75fb43793fc`
Grouped report: `Docs/researches/groups/group-004001-f75fb43793fc_research.md`

## `sources/bpf-next/mm/hwpoison-inject.c`
Debug/testing module for software-injecting memory failures by PFN via debugfs. `hwpoison_inject()` validates privilege and PFN, optionally filters the target page/folio, then calls `memory_failure(..., MF_SW_SIMULATED)`; `hwpoison_unpoison()` calls `unpoison_memory()`.

Important controls are the debugfs knobs under `hwpoison/`: enable flag, device major/minor, page-flag mask/value, and optional memcg inode filter under `CONFIG_MEMCG`. Dependencies include memory-failure internals from `internal.h`, folio/page helpers, debugfs, and CAP_SYS_ADMIN.

Integration role is targeted fault injection for MM testing without hardware poison events. Risks are intentional races and limited scope: filtering is best-effort, non-LRU non-hugetlb pages are mostly unsupported except free buddy pages, and success may mask `-EOPNOTSUPP` as zero. Study note: the filter pipeline is simple and worth reading alongside `hwpoison_filter_register()` declarations in `internal.h`.
