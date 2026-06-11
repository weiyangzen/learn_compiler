# Research: sources/bpf-next/fs/smb/server/unicode.c

Source group: `group-003671-4cf416f4f79b`
Grouped report: `Docs/researches/groups/group-003671-4cf416f4f79b_research.md`

## `sources/bpf-next/fs/smb/server/unicode.c`
- Purpose: SMB filename/string conversion between local codepages and UTF-16LE wire format, including limited reserved-character remapping and UTF-8 surrogate handling.
- Important symbols: `cifs_mapchar()` converts a single UTF-16 code unit or surrogate sequence into the target charset; `smb_utf16_bytes()` precomputes converted size; `smb_from_utf16()` converts inbound UTF-16 safely into caller buffers; `smb_strtoUTF16()` and `smbConvertToUTF16()` handle outbound conversion; `smb_strndup_from_utf16()` allocates decoded strings.
- Dependencies: kernel NLS tables, UTF conversion helpers, unaligned access helpers, and SMB reserved-character constants from common headers.
- Integration role: core string codec used across path parsing, shortname generation, and wire<->VFS name translation.
- Risks: character remapping is intentionally partial, especially around slash/backslash; UTF-8 fallback logic handles surrogate/IVS cases manually and is easy to break; return lengths mix character counts and byte counts depending on function.
- Study notes: distinguish the non-mapped fast path from the `mapchars` path; the comments explain why some Windows-illegal characters are remapped but separators are not.
