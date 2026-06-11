# Research: sources/bpf-next/fs/xfs/scrub/rtrefcount.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtrefcount.c`
Purpose: scrub the realtime refcount btree using the same fragment-counting rmap algorithm as AG refcount scrub, plus rt-extent alignment checks and rt-specific cross-references. Key flow is `xchk_setup_rtrefcountbt` -> `xchk_rtrefcountbt` -> `xchk_rtrefcountbt_rec`, with helpers `xchk_rtrefcountbt_xref_rmap`, `xchk_rtrefcountbt_xref_gaps`, and exported predicates such as `xchk_xref_is_rt_cow_staging`; risks/study notes: records must be rtext-aligned at both start and length, shared must still precede CoW, and `xchk_rtrefcount_mergeable` has the same suspicious initialization guard pattern as the AG variant.
