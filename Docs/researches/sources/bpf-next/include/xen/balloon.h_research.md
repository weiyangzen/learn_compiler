# Research: sources/bpf-next/include/xen/balloon.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/balloon.h`
Public Xen ballooning API: `struct balloon_stats`, target-setting, ballooned-page alloc/free helpers, and init gated by `CONFIG_XEN_BALLOON`. It integrates into memory hotplug/reclaim paths and other Xen-aware allocators; risks are global mutable stats and the semantic distinction between `target_pages` and `target_unpopulated`.
