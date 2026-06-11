# Research: sources/bpf-next/fs/smb/client/reparse.h

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/reparse.h`
- Purpose: shared helpers and declarations for CIFS reparse-point handling.
- Important symbols: `REPARSE_SYM_PATH_MAX`, `IO_REPARSE_TAG_INTERNAL`, `reparse_mkdev`, `wsl_make_kuid`, `wsl_make_kgid`, `reparse_mode_nfs_type`, `reparse_mode_wsl_tag`, `reparse_inode_match`, `cifs_open_data_reparse`.
- Dependencies: CIFS mount flags, inode/fattr/open-info structures, reparse/NFS tag constants from included headers.
- Integration role: lightweight policy layer used by both creation/parsing code and inode revalidation paths.
- Risks: `IO_REPARSE_TAG_INTERNAL` deliberately bypasses strict tag matching; `wsl_make_kuid/kgid` depend on mount override semantics, so wrong mount flags change ownership reconstruction.
- Study notes: this header is the compact map from Linux file mode bits to on-wire reparse tag families.
