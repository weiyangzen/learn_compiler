# Research: sources/bpf-next/fs/xfs/scrub/rtbitmap_repair.c

Source group: `group-003697-9a1fa23002b3`
Grouped report: `Docs/researches/groups/group-003697-9a1fa23002b3_research.md`

## `sources/bpf-next/fs/xfs/scrub/rtbitmap_repair.c`
Purpose: reconstruct rtbitmap contents from gaps in the realtime rmapbt, write the new bitmap into a temporary xfile/temp inode, then atomically exchange data forks and reap the old blocks. Important symbols are xfile helpers (`xfbmp_load/store/copyin/copyout`), gap marking in `xrep_rtbitmap_mark_free`, rebuild driver `xrep_rtbitmap_find_freespace`, and swapout flow `xrep_tempfile_copyin` + `xrep_tempexch_contents`; risks/study notes: free-space marking requires rtext-aligned gaps and no shared/CoW refcount records, repair also fixes geometry and converts unwritten bitmap extents first, and the reservation math is deliberately pessimistic because extent layout is unknown before rebuild.
