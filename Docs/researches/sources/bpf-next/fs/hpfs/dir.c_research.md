# Research: sources/bpf-next/fs/hpfs/dir.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hpfs/dir.c`
- Purpose: directory file operations and lookup for HPFS.
- Important symbols: `hpfs_dir_release()`, `hpfs_dir_lseek()`, `hpfs_readdir()`, `hpfs_lookup()`, and exported `hpfs_dir_ops`.
- Dependencies: dnode traversal utilities (`map_pos_dirent`, `hpfs_de_as_down_as_possible`), inode initialization/read paths, name translation, and directory-position tracking helpers from `dnode.c`.
- Integration role: implements userspace-visible directory enumeration and path resolution, including special handling of synthetic `"."`/`"..”` entries encoded inside HPFS dnodes.
- Risks/study notes: directory positions use custom encoded offsets, with sentinel values `11`, `12`, `13`; several corruption checks convert issues into `-EFSERROR`/`-EIOERROR`. Lookup can initialize some regular-file inodes without reading full fnodes unless EAs force it.
