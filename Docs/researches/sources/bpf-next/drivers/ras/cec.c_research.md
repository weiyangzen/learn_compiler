# Research: sources/bpf-next/drivers/ras/cec.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/cec.c`
- Purpose: collects correctable memory errors by PFN, ages them with a simple decay scheme, and soft-offlines pages that exceed an error threshold.
- Important symbols: global `ce_arr` page-backed sorted array; `cec_add_elem()` for insertion/update/offline; `do_spring_cleaning()` for decay; MCE notifier `cec_notifier()`; debugfs setters and array dump.
- Data structure: each `u64` packs PFN, 2-bit decay generation, and count bits. The array stays sorted by PFN for binary search, while eviction uses the smallest combined decay/count value as an LRU-like heuristic.
- Dependencies: x86 MCE decode chain, memory failure APIs, workqueues for periodic decay, and RAS debugfs root.
- Integration role: generic RAS page-offlining helper, separate from AMD ATL/FMPM. `ras.c` parses the `ras=cec_disable` boot parameter that controls this module.
- Risks: the structure favors simplicity over sophistication; deletions and insertions use `memmove()` over a whole page, which is acceptable but O(n). `del_lru_elem_unlocked()` returns `PFN(ca->array[min_idx])` after deletion/memmove, which makes the returned PFN potentially stale or wrong, though current callers mostly ignore it.
- Study notes: the key behavior is thresholding on repeated correctable errors within the same physical page, with both time-based decay and insertion-count-based spring cleaning.
