# Research: sources/bpf-next/fs/jfs/jfs_unicode.h

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_unicode.h`
- Purpose: declares Unicode conversion APIs and provides small inline helpers for copying, comparing, endian conversion, and uppercasing JFS wide strings.
- Important symbols/configuration: `free_UCSname`, `UniStrncpy_le`, `UniStrncmp_le`, `UniStrncpy_to_le`, `UniStrncpy_from_le`, `UniToupper`, `UniStrupr`; pulls uppercase tables from `nls_ucs2_data.h`.
- Dependencies/integration: used by directory/name handling code to bridge VFS byte names with JFS on-disk Unicode fields; relies on `wchar_t` and little-endian `__le16` forms.
- Risks/study notes: this is utility code, but it still encodes on-disk string semantics; `UniToupper` uses table/range lookups rather than locale-aware Linux APIs, so behavior is explicitly JFS/NLS-table driven.
