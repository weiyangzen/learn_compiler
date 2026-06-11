# Research: sources/bpf-next/fs/smb/server/unicode.h

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/unicode.h`
- Purpose: declarations for SMB Unicode/codepage conversion helpers.
- Important symbols: `smb_strtoUTF16()`, `smb_strndup_from_utf16()`, `smbConvertToUTF16()`, and declared-but-not-shown `ksmbd_extract_sharename()`.
- Dependencies: NLS, kernel Unicode support, and UCS-2 helper tables.
- Integration role: common header for path and filename conversion across ksmbd modules.
- Risks: `ksmbd_extract_sharename()` is declared here but not visible in this subset, so callers need external context.
- Study notes: pair with `unicode.c`; this header mostly defines the API boundary.
