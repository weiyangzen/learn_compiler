# Research: sources/bpf-next/tools/lib/slab.c

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/slab.c`
Purpose: tiny userspace shim for kernel-like allocation APIs `kmalloc`, `kfree`, and `kmalloc_array`. Important symbols: globals `kmalloc_nr_allocated`, `kmalloc_verbose`, GFP gating on `__GFP_DIRECT_RECLAIM`/`__GFP_ZERO`, and `uatomic_inc/dec` accounting. Dependencies/integration: maps onto libc `malloc/calloc/free`, plus `urcu/uatomic.h` and kernel GFP headers, so tests/tools can compile code expecting slab-style interfaces. Risks/study notes: allocation counters are incremented even if `malloc/calloc` return `NULL`, and the `__GFP_ZERO` paths call `memset` without checking `ret`, both of which are visible correctness bugs.
