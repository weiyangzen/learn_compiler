# Research: sources/bpf-next/fs/smb/server/misc.c

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/misc.c`
- Purpose: miscellaneous SMB/path/time helpers: wildcard matching, filename/stream validation, share/path conversion, share-name casefolding, UTF-16 directory name conversion, and NT time conversions.
- Important symbols: `match_pattern()` implements case-insensitive `*`/`?` matching; `ksmbd_validate_filename()` and `parse_stream_name()` gate path components; `convert_to_nt_pathname()` and `convert_to_unix_name()` map between share-relative Windows and Unix paths; `ksmbd_NTtimeToUnix()` and `ksmbd_UnixTimeToNT()` bridge SMB/NTFS timestamps.
- Dependencies: VFS/path helpers (`d_path`, `kstat`), Unicode casefolding (`utf8_casefold`), NLS conversion (`smbConvertToUTF16`), and share config via `struct ksmbd_share_config`.
- Integration role: these are low-level normalization/validation routines likely used across create/query/info paths and share lookup; they sit on correctness boundaries between SMB wire format and Linux pathname semantics.
- Risks: `match_pattern()` explicitly omits DOS wildcard semantics; `parse_stream_name()` assumes a stream suffix format and mutates input with `strsep`; path-prefix checks in `convert_to_nt_pathname()` are security-relevant and rely on `share->path` being canonical.
- Study notes: compare callers of `ksmbd_validate_filename`, `parse_stream_name`, and the path conversion functions to understand where name normalization happens relative to permission checks.
