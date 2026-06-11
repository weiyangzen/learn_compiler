# Research: sources/bpf-next/fs/xfs/scrub/ialloc_repair.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/ialloc_repair.c`
- Purpose: rebuilds both inode allocation btrees from rmap ownership (`OWN_INODES` and `OWN_INOBT`) and installs new staged trees in the AGI.
- Important symbols: `struct xrep_ibt`, reconstruction pipeline `xrep_ibt_find_inodes`, `xrep_ibt_cluster_record`, `xrep_ibt_process_cluster`, overlap check, staging/build path `xrep_ibt_build_new_trees`, old-tree reap `xrep_ibt_remove_old_trees`, entry points `xrep_iallocbt` and `xrep_revalidate_iallocbt`.
- Dependencies/integration: depends on rmapbt being present, `xfarray` for reconstructed records, `xagb_bitmap` for old btree blocks, `xrep_newbt` for staged tree allocation, and AGI/AGF transaction helpers. Repair sets `sc->sick_mask` to both `INOBT` and `FINOBT`.
- Risks/study notes: repair assumes rmap ownership is trustworthy enough to regenerate trees. It intentionally rebuilds both trees together to avoid ambiguous ownership splits. Revalidation temporarily mutates `sc->sm->sm_type`, so callers must preserve/restore it exactly as done here.
