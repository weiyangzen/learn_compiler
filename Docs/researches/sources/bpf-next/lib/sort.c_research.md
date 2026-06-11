# Research: sources/bpf-next/lib/sort.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/sort.c`
- Purpose: generic kernel heapsort implementation with optional custom swap and a `cond_resched()`-enabled nonatomic variant.
- Important symbols: `sort_r()`, `sort_r_nonatomic()`, `sort()`, `sort_nonatomic()`, `__sort_r()`, `do_cmp()`, `do_swap()`, and alignment-based swap helpers `swap_words_64/32` and `swap_bytes`.
- Dependencies/config: uses generic comparator/swap callback typedefs from `linux/sort.h`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, `CONFIG_64BIT`, and scheduler `cond_resched()`.
- Integration role: standard in-kernel sort utility intended to avoid recursion and worst-case quicksort behavior.
- Risks: comparator must satisfy antisymmetry/transitivity; otherwise heapsort correctness falls apart. The `swap_func` special sentinels (`SWAP_WORDS_*`, `SWAP_WRAPPER`) are compact but subtle and worth reading carefully.
- Study notes: this is a bottom-up heapsort, not textbook recursive heapify. Focus on the heap invariants in `__sort_r()` and the branch-free `parent()` helper for byte-offset indexing.
