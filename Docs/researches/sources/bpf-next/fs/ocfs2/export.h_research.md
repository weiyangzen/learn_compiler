# Research: sources/bpf-next/fs/ocfs2/export.h

Source group: `group-003643-4aa65ffcfd6e`
Grouped report: `Docs/researches/groups/group-003643-4aa65ffcfd6e_research.md`

## `sources/bpf-next/fs/ocfs2/export.h`
- Purpose: minimal declaration header for OCFS2 export support.
- Important symbols/configuration: exports only `ocfs2_export_ops`.
- Dependencies: only includes `<linux/exportfs.h>`.
- Integration role: allows superblock setup code elsewhere to attach OCFS2’s `export_operations`.
- Risks and study notes: low complexity; the interesting behavior is entirely in `export.c`.
