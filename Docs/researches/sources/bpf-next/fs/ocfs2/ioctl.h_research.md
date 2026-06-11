# Research: sources/bpf-next/fs/ocfs2/ioctl.h

Source group: `group-003644-cbb8b138dfb2`
Grouped report: `Docs/researches/groups/group-003644-cbb8b138dfb2_research.md`

## `sources/bpf-next/fs/ocfs2/ioctl.h`
- Purpose: header for the exported ioctl/fileattr hooks used by the OCFS2 file/inode operation tables.
- Important symbols/config: declares `ocfs2_fileattr_get()`, `ocfs2_fileattr_set()`, `ocfs2_ioctl()`, and `ocfs2_compat_ioctl()`.
- Dependencies/integration: thin interface layer between VFS operations and `ioctl.c`.
- Risks/study notes: no policy here; ABI behavior lives entirely in `ioctl.c`.
