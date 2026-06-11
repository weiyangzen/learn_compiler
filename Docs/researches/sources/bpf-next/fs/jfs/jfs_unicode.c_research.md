# Research: sources/bpf-next/fs/jfs/jfs_unicode.c

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_unicode.c`
- Purpose: JFS filename conversion helpers between on-disk UCS-2-like little-endian names and Linux byte strings.
- Important symbols/configuration: `jfs_strfromUCS_le()` converts to userspace-visible strings using an optional NLS table; `jfs_strtoUCS()` converts from bytes to wide chars; `get_UCSname()` allocates and fills a `component_name`.
- Dependencies/integration: uses `JFS_SBI(...)->nls_tab`; `jfs_unicode.h` provides the wide-char helpers and `component_name` comes from `jfs_types.h`.
- Risks/study notes: without a codepage, conversion falls back to Latin-1-ish behavior and warns up to five times for non-Latin-1 characters; `get_UCSname()` must be paired with `free_UCSname()` to avoid leaks.
