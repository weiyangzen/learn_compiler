# Research: sources/bpf-next/fs/xfs/scrub/refcount.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/refcount.c`
Purpose: scrub AG refcount btrees, verify record ordering/mergeability, and cross-check shared/CoW extents against rmaps and other space metadata. Key flow is `xchk_setup_ag_refcountbt` -> `xchk_refcountbt` -> `xchk_refcountbt_rec`; the fragment-based verifier (`xchk_refcountbt_rmap_check`, `xchk_refcountbt_process_rmap_fragments`, `xchk_refcountbt_xref_rmap`) reconstructs owner counts from overlapping rmap pieces, while exported xref helpers (`xchk_xref_is_cow_staging`, `xchk_xref_is_not_shared`, `xchk_xref_is_not_cow_staging`) are reused by other scrubbers; risks/study notes: gap checking relies on ordered rmaps, domain ordering must be shared before CoW, and `xchk_refcount_mergeable` looks suspicious because its “prev_rec not initialized” guard tests `> 0`, which would disable merge detection if read literally.
