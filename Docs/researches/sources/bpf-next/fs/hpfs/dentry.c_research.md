# Research: sources/bpf-next/fs/hpfs/dentry.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/dentry.c`
- Purpose: HPFS dcache hashing and comparison with filesystem-specific case-folding and trailing-dot/space normalization.
- Important symbols: `hpfs_hash_dentry()`, `hpfs_compare_dentry()`, `hpfs_dentry_operations`.
- Dependencies: name helpers `hpfs_adjust_length`, `hpfs_upcase`, `hpfs_chk_name`, `hpfs_compare_names`.
- Integration role: ensures VFS dentry lookup semantics match HPFS filename rules rather than raw byte strings.
- Risks/study notes: special handling for `"."` and `".."` bypasses normal trimming. Invalid lookup names are rejected in compare, not only during create/lookup paths.
