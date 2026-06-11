# Research: sources/bpf-next/fs/hpfs/alloc.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/alloc.c`
- Purpose: free-space bitmap management, sector/dnode allocation, freeing, and discard support for HPFS.
- Important symbols: allocation accounting helpers (`hpfs_claim_*`), `hpfs_chk_sectors()`, `hpfs_alloc_sector()`, `hpfs_alloc_if_possible()`, `hpfs_free_sectors()`, `hpfs_check_free_dnodes()`, `hpfs_alloc_dnode/fnode/anode()`, and `hpfs_trim_fs()`.
- Dependencies: bitmap mapping from `map.c`, four-sector buffer helpers, discard API `sb_issue_discard`, and superblock state in `hpfs_sb_info`.
- Integration role: underpins file growth, directory tree maintenance, EA storage, and online discard/trimming. Distinguishes general free-space bitmaps from the dedicated dirband bitmap.
- Risks/study notes: many paths assume 1-sector or 4-sector allocation units; dirband dnodes are special-cased. The code mutates cached free counts optimistically and poisons them to `-1` on underflow/overflow. Preallocation in `hpfs_alloc_sector()` can invalidate a successful primary allocation if follow-on reservation fails.
