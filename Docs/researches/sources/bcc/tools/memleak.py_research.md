# Research: sources/bcc/tools/memleak.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/memleak.py`
- Purpose: leak detector for outstanding user-space or kernel allocations, supporting individual allocation tracing, outstanding-allocation reports, or combined stack summaries.
- Important symbols/config: core maps are `allocs` (address -> `alloc_info_t`), `combined_allocs` (stack -> aggregate), `sizes` for in-flight allocation sizes, `memptrs` for `posix_memalign`, and `stack_traces`; macros configure size filters, sampling, stack flags, and optional “missing free” workaround.
- Dependencies/integration: user mode attaches uprobes/uretprobes to libc allocator symbols in a chosen object (`-O`), while kernel mode uses `kmem`/`percpu` tracepoints rather than kprobes for better PFN/page coverage; `--symbols-prefix` supports alternate allocator symbol prefixes.
- Risks/study notes: combined stats are maintained in-kernel for cheap reporting but can diverge if frees are missed; sampling uses `ktime % N`, which is approximate rather than true random sampling; symbolization path differs between kernel and user mode.
