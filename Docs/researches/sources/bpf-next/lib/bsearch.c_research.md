# Research: sources/bpf-next/lib/bsearch.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/bsearch.c`
- Purpose: exported generic binary search wrapper.
- Important symbols: `bsearch()` delegates entirely to `__inline_bsearch`; marked `NOKPROBE_SYMBOL`.
- Dependencies/config: depends on `linux/bsearch.h` inline implementation and kprobes exclusion support.
- Integration role: stable out-of-line symbol for kernel users that want libc-like binary search semantics.
- Risks: correctness assumes caller provides sorted data and comparison function consistent with sort order.
- Study notes: this file is just the exported shim, not the search algorithm itself.
