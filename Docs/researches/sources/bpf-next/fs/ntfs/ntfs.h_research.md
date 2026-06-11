# Research: sources/bpf-next/fs/ntfs/ntfs.h

Source group: `group-003633-96b92c855deb`
Grouped report: `Docs/researches/groups/group-003633-96b92c855deb_research.md`

## `sources/bpf-next/fs/ntfs/ntfs.h`
Purpose: umbrella NTFS driver header with core constants, unit-conversion helpers, exported operation tables, and function declarations.

Important symbols/configuration:
- Geometry/record macros: `NTFS_MFT_NR_TO_PIDX`, `NTFS_MFT_NR_TO_POFS`, `NTFS_B_TO_CLU`, `NTFS_CLU_TO_B`, `NTFS_B_TO_SECTOR`.
- Constants: `NTFS_BLOCK_SIZE`, `NTFS_MAX_NAME_LEN`, `STANDARD_COMPRESSION_UNIT`, `MAX_COMPRESSION_CLUSTER_SIZE`.
- Inline helpers for bytes/clusters/folios/sectors.
- Extern declarations for slab caches, ops tables, MST helpers, Unicode conversion, block I/O, volume flag functions.

Dependencies:
- Includes `volume.h`, `layout.h`, `inode.h`, plus core kernel headers.

Integration role:
- Shared vocabulary for nearly all NTFS source files; many call sites use both macro and inline versions of geometry conversions.

Risks/study notes:
- There is duplication between macro and inline conversion helpers; keep semantics aligned when auditing changes.
- `NTFS_B_TO_SECTOR` shifts by `sb->s_blocksize_bits`, so sector math here is really block-device logical block math, not always 512-byte sectors.
