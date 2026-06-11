# Research: sources/bpf-next/lib/string_helpers.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/string_helpers.c`
- Purpose: higher-level string formatting/parsing/escaping helpers beyond libc-like primitives.
- Important symbols: `string_get_size()`, `parse_int_array*()`, `string_unescape()`, `string_escape_mem()`, `kstrdup_quotable*()`, `kasprintf_strarray()/kfree_strarray()`, `skip_spaces()`, `strim()`, `sysfs_streq()`, `match_string()`, `strreplace()`, `memcpy_and_pad()`, and fortify reporting helpers under `CONFIG_FORTIFY_SOURCE`.
- Dependencies/config: generic kernel formatting, allocators, usercopy helpers, device-managed resources, and KUnit headers only for local test/bug support includes.
- Integration role: shared utility layer for sysfs/proc parsing, safe logging, string normalization, and small managed-allocation patterns.
- Risks: escaping/unescaping behavior is flag-order dependent; `ESCAPE_NAP/NP/NA` precedence matters. `parse_int_array()` returns arrays with count stored at index 0 by `get_options()` convention, which callers must know.
- Study notes: split the file mentally into formatting/parsing helpers, escape/unescape state machines, and convenience allocators. The fortify section is reporting glue, not core string manipulation.
