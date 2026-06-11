# Research: sources/bpf-next/mm/hugetlb_cma.h

Source group: `group-004000-3b3fdab236c8`
Grouped report: `Docs/researches/groups/group-004000-3b3fdab236c8_research.md`

## `sources/bpf-next/mm/hugetlb_cma.h`
- Purpose: internal CMA adapter header exposing hugetlb/CMA hooks and compile-time stubs.
- Important symbols/configuration: all interfaces are gated by `CONFIG_CMA`; non-CMA builds get inline no-op or `NULL`/`false`/`0` fallbacks.
- Dependencies: `struct folio`, `struct hstate`, `struct huge_bootmem_page`, `nodemask_t`; included by hugetlb core.
- Integration role: keeps hugetlb core free of `#ifdef CONFIG_CMA` noise by centralizing the conditional ABI.
- Risks: callers must treat stub returns as feature absence, not errors; semantics differ between “feature unavailable” and “allocation failed”.
- Study notes: useful as the minimal contract for CMA support: allocate/free frozen folios, bootmem reservation, total-size/policy queries, and early-CMA decision logic.
