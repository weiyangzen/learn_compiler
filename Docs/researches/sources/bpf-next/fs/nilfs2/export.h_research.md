# Research: sources/bpf-next/fs/nilfs2/export.h

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/export.h`
- Purpose/integration: declares NFS/exportfs integration points and NILFS file-handle payload format.
- Key symbols/deps: `extern const struct export_operations nilfs_export_ops;` and packed `struct nilfs_fid` containing checkpoint number, inode number, generation, and optional parent identity.
- Risks/study notes: `struct nilfs_fid` is externally visible ABI for export handles; field order/packing matter.
