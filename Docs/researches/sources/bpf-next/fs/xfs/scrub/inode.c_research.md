# Research: sources/bpf-next/fs/xfs/scrub/inode.c

Source group: `group-003695-84b948d92cb3`
Grouped report: `Docs/researches/groups/group-003695-84b948d92cb3_research.md`

## `sources/bpf-next/fs/xfs/scrub/inode.c`
- Purpose: inode scrub setup plus core inode validation and cross-reference checks.
- Important symbols: setup path `xchk_setup_inode`, handle install helper `xchk_install_handle_iscrub`, dinode field validators (`xchk_inode_extsize`, `xchk_inode_cowextsize`, `xchk_inode_flags`, `xchk_inode_flags2`, `xchk_dinode`), cross-reference helpers (`xchk_inode_xref_finobt`, `_bmap`, `_xref`), and entry point `xchk_inode`.
- Dependencies/integration: combines safe/untrusted iget paths, fallback direct inobt/imap reasoning when iget fails, AGI locking for unstable cases, reflink/shared-extent checks, unlinked-list consistency, and rmap/finobt/bmap cross-reference helpers.
- Risks/study notes: setup distinguishes “inode truly absent/free” from “inode allocated but too corrupt to iget”. Many validations are advisory (`warning`, `preen`) rather than hard corruption. Metadir restrictions are enforced during scrub-by-handle to avoid deadlock-prone scan recursion.
