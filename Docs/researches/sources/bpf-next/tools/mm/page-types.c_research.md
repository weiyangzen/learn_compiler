# Research: sources/bpf-next/tools/mm/page-types.c

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/mm/page-types.c`
Large userspace inspector for page flags, pagemap, cgroup ownership, mapcount, page-idle state, and hwpoison controls. Important symbols: pagemap ABI bit macros (`PM_*`), overloaded/internal KPF bits, option globals, `expand_overloaded_flags()`, `walk_pfn()/walk_vma()/walk_page_cache()`, parsers for addr/bit/cgroup filters, and output helpers for raw/ranged/summary modes. Dependencies: `/proc/kpageflags`, `/proc/kpagecount`, `/proc/kpagecgroup`, `/proc/<pid>/{maps,pagemap}`, `debugfs__mount()` from `api/fs/fs.h`, `mincore/madvise/mmap`, kernel UAPI headers. Risks/study notes: extremely ABI-sensitive to kernel pagemap/kpageflags formats, many operations need privilege, file-cache walking uses SIGBUS recovery and subtle pointer arithmetic, and overloaded-flag interpretation intentionally differs between raw and normal mode.
