# Research: sources/bpf-next/fs/ocfs2/symlink.h

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/symlink.h`
- Purpose: tiny header exposing symlink inode/address-space operations and a helper to classify fast symlinks.
- Important symbol: `ocfs2_inode_is_fast_symlink()` treats `S_ISLNK(inode->i_mode) && inode->i_blocks == 0` as the fast-symlink predicate.
- Integration role: lets inode setup code decide whether symlink contents live inline or in regular data blocks.
- Risk: the heuristic depends on OCFS2’s inode accounting convention that inline symlinks consume zero data blocks.
