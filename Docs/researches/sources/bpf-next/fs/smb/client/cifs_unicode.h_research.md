# Research: sources/bpf-next/fs/smb/client/cifs_unicode.h

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_unicode.h`
- Purpose: declarations and constants for CIFS unicode/remap handling.
- Important symbols/configuration: defines SFM remap code points, remap mode constants `NO_MAP_UNI_RSVD`, `SFM_MAP_UNI_RSVD`, `SFU_MAP_UNI_RSVD`, conversion function prototypes, and inline `cifs_remap()` that derives remap mode from `cifs_sb_info` mount flags.
- Dependencies: NLS, UCS2 utilities, CIFS mount-state definitions, and shared CIFS globals.
- Integration role: small public interface that connects mount policy (`CIFS_MOUNT_MAP_SFM_CHR`, `CIFS_MOUNT_MAP_SPECIAL_CHR`) to the conversion implementation in `cifs_unicode.c`.
- Risks: remap choice is mutually exclusive, matching the comment that mixed schemes would break round-tripping of names returned by `readdir`.
- Study notes: this header documents the semantic reason the client chooses only one reserved-character mapping mode at a time.
