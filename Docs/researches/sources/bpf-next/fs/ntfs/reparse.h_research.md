# Research: sources/bpf-next/fs/ntfs/reparse.h

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/reparse.h`
Purpose: public interface for reparse-point support.

Important symbols:
- `reparse_index_name[]`.
- `ntfs_make_symlink()`, `ntfs_reparse_tag_dt_types()`, `ntfs_reparse_set_wsl_symlink()`, `ntfs_reparse_set_wsl_not_symlink()`, `ntfs_delete_reparse_index()`, `ntfs_remove_ntfs_reparse_data()`.

Risks/study notes:
- `ntfs_remove_ntfs_reparse_data()` is declared here but not defined in the provided subset; verify external implementation before tracing callers.
