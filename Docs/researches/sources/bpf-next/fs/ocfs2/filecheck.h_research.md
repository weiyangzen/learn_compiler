# Research: sources/bpf-next/fs/ocfs2/filecheck.h

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/filecheck.h`
- Purpose: public definitions for online file-check infrastructure.
- Important symbols/configuration: enumerates file-check result codes (`OCFS2_FILECHECK_ERR_*`), queue bounds (`OCFS2_FILECHECK_MAXSIZE`, `MINSIZE`), operation types (`CHK`, `FIX`, `SET`), and the per-superblock sysfs container `struct ocfs2_filecheck_sysfs_entry`.
- Dependencies: basic Linux types/list/completion/kobject usage through transitive includes.
- Integration role: consumed by mount/superblock lifecycle code and `filecheck.c`.
- Risks and study notes: result codes are ABI-like from the sysfs user’s perspective because they are rendered as strings and stored in the in-memory history list.
