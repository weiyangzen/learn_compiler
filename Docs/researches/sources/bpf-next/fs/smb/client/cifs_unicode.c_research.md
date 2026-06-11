# Research: sources/bpf-next/fs/smb/client/cifs_unicode.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_unicode.c`
- Purpose: charset and UTF-16 conversion layer for CIFS pathnames and names, including SMB-reserved character remapping modes.
- Important symbols/configuration: `cifs_mapchar()` converts one UTF-16 code unit sequence into local charset, with SFM/SFU remap handling and UTF-8 surrogate/IVS fallback; `cifs_from_utf16()` and `cifs_utf16_bytes()` decode server names; `cifs_strtoUTF16()` and `cifsConvertToUTF16()` encode local names for the wire; `cifs_strndup_from_utf16()` / `_to_utf16()` allocate converted copies.
- Dependencies: NLS tables, UTF-8/UTF-16 helpers, remap constants from `cifs_unicode.h`, mount flags via callers, and CIFS debug logging.
- Integration role: path/name translation layer between SMB’s UTF-16LE wire format and Linux local charset expectations, including compatibility mappings for otherwise illegal filename characters.
- Risks: non-UTF8 codepages cannot represent surrogate-pair/IVS paths robustly; unsupported characters degrade to `?`; remapping intentionally avoids slash/backslash due to broader path-building assumptions; end-of-component logic for SFM remapping is subtle and symlink-sensitive.
- Study notes: sizing helpers are conservative because local charset expansion is variable-width; some functions use `strlen(src)` even when a max length exists, so callers must pass properly terminated input.
