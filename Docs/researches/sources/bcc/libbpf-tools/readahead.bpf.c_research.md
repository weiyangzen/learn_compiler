# Research: sources/bcc/libbpf-tools/readahead.bpf.c

Source group: `group-000068-854d89c810dd`
Grouped report: `Docs/researches/groups/group-000068-854d89c810dd_research.md`

## `sources/bcc/libbpf-tools/readahead.bpf.c`

Purpose: eBPF instrumentation for filesystem read-ahead effectiveness. It tracks when read-ahead-driven page allocations happen, when those pages are later accessed, and records latency-to-use into a histogram plus unused/total counters.

Important symbols/configuration:
- Maps:
  - `in_readahead`: per-PID marker that current execution is inside read-ahead.
  - `birth`: maps `struct page *` to allocation timestamp.
- Global `struct hist hist = {}` in BSS for mmap-readable summary output.
- Probe flow:
  - `do_page_cache_ra`: mark current PID as inside read-ahead.
  - `alloc_done()`: on allocation return, if PID is in read-ahead, timestamp the page and increment `hist.unused`/`hist.total`.
  - `do_page_cache_ra_ret`: clear per-PID read-ahead marker.
  - `mark_accessed()`: if page has a birth timestamp, compute age bucket via `log2l(delta / 1000000U)`, increment histogram, decrement `unused`, delete birth entry.
  - Access hooks exist for both `folio` and `page` APIs.

Dependencies:
- Shared histogram definition from [`readahead.h`](/home/sansha/Github/learn_compiler/sources/bcc/libbpf-tools/readahead.h).
- `bits.bpf.h` provides `log2l`.
- Kernel fentry/fexit attachment support and page/folio types from `vmlinux.h`.

Integration role:
- Supplies live counters in BSS and uses hash maps for in-kernel correlation between allocation and later access.
- User space only needs to attach the right kernel symbols and then read `obj->bss->hist`.

Risks:
- `in_readahead` is keyed only by PID (`u32` low half of `bpf_get_current_pid_tgid()`), so it is effectively TID-scoped only because the low 32 bits are returned; this subtlety matters for concurrency interpretation.
- `alloc_done()` does not check for null `ret`/`page`; it assumes hooked allocation-return sites provide valid pages.
- `birth` keyed by raw `struct page *` depends on page lifetime and timely cleanup.
- `delta / 1000000U` can be zero for sub-millisecond access, so `log2l(0)` behavior depends on helper implementation in `bits.bpf.h`.

Study notes:
- The `unused` counter is incremented at allocation and decremented only when the page is later accessed, so it represents currently unaccessed read-ahead pages rather than a final-only count.
- BSS-based aggregation avoids explicit map iteration in user space.
